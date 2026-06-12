# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/pcie.c

## Purpose

`pcie.c` is the PCI Express bus implementation for the Marvell/NXP `mwifiex` wireless driver. It binds supported PCIe devices, maps PCI BARs, allocates DMA rings, downloads firmware, moves command/data/event traffic between host and firmware, handles PCI interrupts, power management, firmware dumps, and PCI function reset recovery.

## Important APIs and Data Structures

- `mwifiex_pcie_probe()` allocates `struct pcie_service_card`, selects chip-specific `struct mwifiex_pcie_device` data from the PCI ID table, initializes quirk state, and registers the card with the shared mwifiex core through `mwifiex_add_card()`.
- `pcie_ops` is the `struct mwifiex_if_ops` vtable exported to the common mwifiex core. It supplies PCIe implementations for interface init/cleanup, firmware download, interrupt processing, host-to-card transfer, wakeup, command/event completion, device dump, card reset, and up/down recovery.
- `mwifiex_reg_8766`, `mwifiex_reg_8897`, and `mwifiex_reg_8997` describe chip-specific scratch registers, ring pointer masks, rollover bits, descriptor flags, sleep-cookie support, firmware-dump registers, and PFU descriptor enablement.
- `mwifiex_pcie8766`, `mwifiex_pcie8897`, and `mwifiex_pcie8997` bind register maps to firmware block size, TX buffer size, firmware dump capability, memory dump regions, and extended-scan support.
- DMA helpers `mwifiex_map_pci_memory()` and `mwifiex_unmap_pci_memory()` attach DMA addresses to SKBs using mwifiex mapping helpers.
- Register helpers `mwifiex_write_reg()`, `mwifiex_read_reg()`, and `mwifiex_read_reg_byte()` access BAR2 through `card->pci_mmap1`.
- Ring management functions allocate, initialize, clean, and free TX, RX, event, command-response, and sleep-cookie buffers.
- `mwifiex_pcie_interrupt()` is the IRQ top half; `mwifiex_process_int_status()` is the main-work interrupt dispatcher.

## Control Flow

Probe begins in the PCI core via `mwifiex_pcie_probe()`. The driver allocates `pcie_service_card`, copies chip metadata from `pci_device_id.driver_data`, validates any device-tree compatible string, initializes DMI/platform quirks, then calls `mwifiex_add_card()` with `pcie_ops`.

Interface initialization enters through `pcie_ops.init_if` and `mwifiex_init_pcie()`. The function enables the PCI device, sets bus mastering, restricts coherent DMA to 32 bits, requests and maps BAR0 and BAR2, then allocates rings and interface buffers through `mwifiex_pcie_alloc_buffers()`.

Runtime registration enters through `pcie_ops.register_dev` and `mwifiex_register_dev()`. It stores the adapter in the card, requests MSI-X/MSI/shared IRQs, propagates PCIe capabilities into `mwifiex_adapter`, and selects a firmware filename by PCI device and revision.

Firmware download is handled by `mwifiex_prog_fw_w_helper()`. It disables host interrupts, optionally extracts the Wi-Fi segment from combo firmware after FLR, polls firmware-requested block lengths from `cmd_size`, copies each block into an SKB, sends it through `mwifiex_pcie_send_boot_cmd()`, waits for doorbell acknowledgment, handles helper CRC retry indications, and advances until the image is consumed.

Normal host-to-card traffic enters `mwifiex_pcie_host_to_card()`. Data packets go to `mwifiex_pcie_send_data()`, which writes a PCIe interface header, DMA-maps the SKB, fills a TX descriptor, advances the TX write pointer, writes the pointer register, and signals `CPU_INTR_DNLD_RDY` unless batching is possible. Commands go to `mwifiex_pcie_send_cmd()`, which maps the command SKB, programs command and command-response physical addresses, writes command size, and rings `CPU_INTR_DOOR_BELL`.

Interrupt handling starts in `mwifiex_pcie_interrupt()`, which records pending bits through `mwifiex_interrupt_status()` and queues main work. `mwifiex_process_int_status()` consumes `HOST_INTR_DNLD_DONE`, `HOST_INTR_UPLD_RDY`, `HOST_INTR_EVENT_RDY`, and `HOST_INTR_CMD_DONE` by calling TX completion, RX upload, event upload, and command-response completion handlers. Non-MSI interrupt mode masks and re-enables host interrupts around this processing.

RX and event paths are ring based. `mwifiex_pcie_process_recv_data()` reads firmware's RX write pointer, unmaps each completed RX SKB, validates the mwifiex interface length, queues or handles the packet, allocates and maps a replacement SKB, refills the descriptor, advances the RX read pointer, and writes it back. `mwifiex_pcie_process_event_ready()` takes an event SKB from the event ring and defers pointer advancement until `mwifiex_pcie_event_complete()` remaps and returns the buffer.

Command responses are handled by `mwifiex_pcie_process_cmd_complete()`. It unmaps the command-response buffer, frees the sent command SKB, trims the response to its embedded length, routes sleep-confirm responses specially, otherwise attaches the response SKB to `adapter->curr_cmd`, clears firmware's response-buffer address registers, and waits for `mwifiex_pcie_cmdrsp_complete()` to remap a reusable buffer.

Reset and dump work is serialized through `card->work`. Device coredump schedules firmware dump work. Card reset schedules `pci_try_reset_function()`, with `mwifiex_pcie_reset_prepare()` and `mwifiex_pcie_reset_done()` integrating with PCI error handlers and optionally invoking the D3cold quirk.

## Dependencies

- Kernel PCI APIs: `pci_enable_device()`, `pci_set_master()`, BAR request/iomap/release, MSI/MSI-X, PCI error handlers, power state APIs, and FLR/reset helpers.
- Kernel DMA and SKB APIs: coherent ring allocation, streaming DMA mapping, `dev_alloc_skb()`, `skb_put()`, `skb_pull()`, `skb_trim()`, and SKB queues.
- Kernel workqueue, completion, spinlock, timer, PM sleep, and coredump hooks.
- mwifiex core headers and helpers from `decl.h`, `ioctl.h`, `util.h`, `fw.h`, `main.h`, `wmm.h`, `11n.h`, `pcie.h`, and `pcie_quirks.h`.
- Firmware contracts: PCIe scratch registers, interface headers, command IDs, host interrupt bits, ring pointer layout, sleep cookie values, and firmware dump protocol.

## Integration Points

- PCI binding is declared by `mwifiex_ids[]`, `MODULE_DEVICE_TABLE(pci, ...)`, and `module_pci_driver(mwifiex_pcie)`.
- The common mwifiex core calls into this file via `pcie_ops`; the file calls back into shared logic for card registration/removal, command queues, RX packet handling, TX completion, sleep handling, firmware dump packaging, shutdown, and software reinitialization.
- `pcie_quirks.c` supplies `mwifiex_initialize_quirks()` and `mwifiex_pcie_reset_d3cold_quirk()`, used during probe and reset preparation.
- `pcie.h` supplies register constants, descriptor structures, card state, and TX-ring helper predicates.
- Firmware filename constants from `pcie.h` are exposed as `MODULE_FIRMWARE()` entries for userspace firmware loading.

## Risks

- Ring pointer semantics differ between 88W8766P and 88W8897/88W8997. Incorrect masks, rollover bits, or pointer increments can corrupt TX/RX ownership and hang the firmware.
- PFU and non-PFU descriptor formats share the same logical rings but different layouts. Any descriptor change must update both paths.
- The code depends on several firmware workarounds: repeated wakeup writes for 88W8897, a post-TX register read to keep the bus active, combo-firmware Wi-Fi extraction after FLR, and D3cold reset quirks for some platforms.
- RX error exits after allocating or mapping replacement SKBs can leak resources if new paths are added without matching unmap/free handling.
- Command-response ownership is subtle: `card->cmdrsp_buf` is intentionally set to `NULL` while the core owns the response SKB, then restored in `cmdrsp_complete`.
- Firmware dump grows vmalloc buffers dynamically if preallocation is short; failures can leave partial dump state.
- Cleanup avoids `cancel_work_sync()` during PCI reset failure paths to prevent deadlock, so reset-state changes must preserve this distinction.

## Test and Build Signals

- Built when `CONFIG_MWIFIEX_PCIE` selects `mwifiex_pcie.o`; the local Makefile composes it from `pcie.o` and `pcie_quirks.o`.
- The core mwifiex object includes shared scan/command/RX/TX logic used by this bus implementation.
- Compile-time signals should include PCI, PM sleep, MSI/MSI-X, DMA, and firmware-loading coverage.
- Runtime validation signals include successful PCI probe, BAR mapping logs, IRQ request success, firmware download completion, `FIRMWARE_READY_PCIE`, scan/connect traffic over command and data rings, suspend/resume wakeup, firmware dump on coredump, and reset recovery through `reset_prepare`/`reset_done`.
