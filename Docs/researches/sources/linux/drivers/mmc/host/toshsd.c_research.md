# Research: sources/linux/drivers/mmc/host/toshsd.c

## Purpose

`toshsd.c` implements a PCI MMC/SD host driver for Toshiba Secure Digital Host Controller hardware with PCI ID `PCI_VENDOR_ID_TOSHIBA:0x0805`. It provides a PIO-only MMC host, programs Toshiba PCI config and MMIO registers, handles card detect/write protect, command and data interrupts, threaded PIO transfer, clock/power/bus-width changes, LED control, and suspend/resume power management.

## Important APIs and Data Structures

- `struct toshsd_host`, defined in `toshsd.h`, stores the PCI device, MMC host, spinlock, active request/command/data, SG mapping iterator, and MMIO base.
- `toshsd_ops` exposes `.request`, `.set_ios`, `.get_ro`, and `.get_cd`.
- `toshsd_irq()` is the hard IRQ handler; `toshsd_thread_irq()` performs data-port PIO transfer after read/write-ready interrupts.
- `toshsd_init()`, `__toshsd_set_ios()`, `toshsd_start_cmd()`, and `toshsd_start_data()` are the central hardware programming helpers.
- `toshsd_driver` is a `pci_driver` registered with `module_pci_driver()`.

## Control Flow

Probe enables the PCI device, allocates an MMC host, requests PCI regions, maps BAR 0, sets MMC capabilities and frequency limits, initializes the spinlock, resets/configures hardware, requests a shared threaded IRQ, registers the host, and asks PM to ignore children during suspend decisions.

Requests first check the card-present bit. Under the spinlock, the active request is stored, data transfers initialize `sg_mapping_iter` and block registers, the LED is enabled, and `toshsd_start_cmd()` writes argument and command type bits. The hard IRQ filters masked status, handles card insertion/removal by clearing status and calling `mmc_detect_change()`, wakes the thread for read/write-ready data interrupts, handles command response completion in `toshsd_cmd_irq()`, and finishes data requests in `toshsd_data_end_irq()`. The threaded IRQ maps the next SG chunk and reads or writes one block-sized chunk through the 32-bit data port.

Command response handling reorders R2 responses manually and handles short responses from two 16-bit registers. Data completion sets `bytes_xfered`, clears stop-internal action, and calls `toshsd_finish_request()`. `set_ios()` computes a power-of-two divider from `HCLK`, controls PCI power registers, and programs 1-bit or 4-bit transfer width. Suspend powers the controller down and puts PCI into D3hot; resume restores PCI state and reinitializes hardware.

## Dependencies

- Register and bit definitions from `toshsd.h`.
- Linux PCI, MMC host/core, scatterlist iterator, interrupt, PM, delay, module, and MMIO APIs.
- Hardware response/data transfer is direct PIO through mapped PCI BAR registers.

## Integration Points

- PCI device table matches Toshiba vendor ID and device `0x0805`.
- Card detect and write protect are reported from controller status bits rather than GPIO helpers.
- Shared IRQ handling cooperates through status/mask filtering and returns `IRQ_NONE` when no relevant bits are set.
- PM hooks are wired through `DEFINE_SIMPLE_DEV_PM_OPS()` into the PCI driver's `driver.pm`.

## Risks

- There is no DMA path and no explicit software timeout; stalled commands rely on hardware timeout bits or external MMC timeout behavior.
- `WARN_ON(host->mrq != NULL)` does not reject overlapping requests, so defensive behavior depends on the MMC core never issuing concurrent requests.
- Error recovery for non-timeout buffer errors reinitializes hardware and restores IOS, but the request completion path around that reset is delicate.
- Data PIO transfers use `count >> 2`, so non-4-byte counts need scrutiny against advertised block-size limits.
- STOP_TRANSMISSION is treated specially and completed immediately with a fabricated response.

## Test and Build Signals

- Build requires PCI and MMC host support plus `toshsd.h`.
- Runtime diagnostics include timeout, CRC, buffer status, detailed error status, spurious IRQ, and MMIO/IRQ debug messages.
- Tests should cover insertion/removal IRQs, no-card request rejection, 1-bit and 4-bit modes, clock divisors, read/write PIO, multi-block auto-CMD12, STOP command behavior, write-protect reporting, suspend/resume, and shared IRQ filtering.

