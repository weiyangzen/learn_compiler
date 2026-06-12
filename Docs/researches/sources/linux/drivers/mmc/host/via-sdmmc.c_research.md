# Research: sources/linux/drivers/mmc/host/via-sdmmc.c

## Purpose

`via-sdmmc.c` is a PCI MMC/SD host driver for the VIA 9530 SD/MMC controller. It binds through `struct pci_driver via_sd_driver`, exposes a `struct mmc_host` to the MMC core, programs controller/DDMA/PCI-control register blocks, and handles card detection, command completion, data DMA completion, timeouts, remove, and system sleep restore.

## Important APIs/Data Structures

- `struct via_crdr_mmc_host` is the private host state. It stores the active `mmc_request`, `mmc_command`, and `mmc_data`, the three MMIO sub-bases (`sdhc_mmiobase`, `ddma_mmiobase`, `pcictrl_mmiobase`), PM register snapshots, work items, timeout timer, spinlock, power state, reject flag, and quirk bits.
- `struct sdhcreg` and `struct pcictrlreg` snapshot controller and PCI-control registers for reset and suspend/resume.
- `via_sdc_ops` implements the MMC host callbacks: `.request`, `.set_ios`, and `.get_ro`.
- Register defines cover SD command/data status bits, DDMA registers, PCI clock/power/interrupt controls, and the VIA clock encoding in `enum PCI_HOST_CLK_CONTROL`.
- `via_ids` matches `PCI_VENDOR_ID_VIA` with `PCI_DEVICE_ID_VIA_9530`.

## Control Flow

- Probe enables the PCI function, requests regions, allocates `mmc_host`, maps BAR0, derives MMIO sub-block bases, powers/resets the controller, initializes the MMC host, requests the shared IRQ, enables controller interrupts, applies a Lenovo power-delay quirk, and calls `mmc_add_host()`.
- Requests enter through `via_sdc_request()`. The driver clears stale W1C status, rejects absent cards or remove-time requests with `-ENOMEDIUM`, then calls `via_sdc_send_command()`.
- `via_sdc_send_command()` arms a timeout, encodes the response type and command opcode, prepares a single DMA segment for data requests through `via_sdc_preparedata()`, sets single/multi read/write bits, writes the argument, and starts the command.
- Interrupts flow through `via_sdc_isr()`, which verifies the PCI SDC interrupt source, masks/acknowledges SD status, schedules card-detect work, dispatches command bits to `via_sdc_cmd_isr()`, and dispatches data bits to `via_sdc_data_isr()`.
- Command completion reads response registers in `via_sdc_finish_command()`. Data completion unmaps DMA, sets `bytes_xfered`, sends a stop command if present, or queues `finish_bh_work`.
- `via_sdc_finish_bh_work()` deletes the timeout timer, clears active pointers, and calls `mmc_request_done()`.
- Card-detect work resets DDMA, handles removal during transfer, may reset/restore the controller, and notifies the MMC core with `mmc_detect_change()`.
- Suspend saves PCI/SDC registers and enables device wakeup. Resume performs power/reset sequencing, restores PCI registers, and reinitializes SDC state with saved command/timeout/clock/extctrl fields.

## Dependencies

- Kernel PCI, MMC host, DMA mapping, interrupt, workqueue, timer, PM, and MMIO APIs.
- Hardware requires a VIA register layout with SDC, DDMA, and PCI-control sub-blocks in BAR0.
- Uses `system_bh_wq` for bottom-half style request completion and card/error processing.
- Assumes data SG mapping collapses to exactly one DMA segment; the host advertises `mmc->max_segs = 1`.

## Integration Points

- Registers as a PCI driver via `module_pci_driver(via_sd_driver)`.
- Presents an MMC host through `mmc_add_host()` and completes requests with `mmc_request_done()`.
- Notifies card changes with `mmc_detect_change()`.
- Uses `mmc_host_ops` to receive core requests, IOS changes, and write-protect queries.
- Power management is wired through `DEFINE_SIMPLE_DEV_PM_OPS()` and `pm_sleep_ptr()`.

## Risks

- `via_sdc_preparedata()` uses `BUG_ON(count != 1)`, so an unexpected DMA mapping result can crash the kernel instead of failing the request.
- Timeout, ISR, card-detect, and remove paths all manipulate `host->mrq`, `host->cmd`, and `host->data`; the spinlock is central to preventing double completion.
- The DDMA path forces clock from 375 kHz to 8 MHz because DMA cannot work at the low clock, which can disturb early-card timing assumptions.
- Remove queues completion work while `mmc_remove_host()` proceeds; cancellation order must remain correct to avoid completing after teardown.
- Power-voltage handling is encoded through `host->power` and PCI gate bits; mistakes can cause unstable card power or incorrect 1.8 V/3.3 V behavior.

## Test/Build Signals

- Build coverage should include `CONFIG_MMC`, PCI, PM sleep, and this host driver as built-in/module.
- Runtime signals include successful PCI probe logging, `mmc_add_host()` creating a host, card insertion/removal via `mmc_detect_change()`, and clean request completion under reads, writes, and multi-block transfers.
- Regression tests should exercise command timeout, data CRC/timeout, card removal during transfer, remove while a request is active, and suspend/resume with a card present.
- The single-SG and DMA-clock limitations are important test constraints: high-level MMC tests should use request sizes and SG layouts that match the advertised caps.
