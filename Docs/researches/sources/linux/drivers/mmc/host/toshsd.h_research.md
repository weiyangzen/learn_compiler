# Research: sources/linux/drivers/mmc/host/toshsd.h

## Purpose

`toshsd.h` is the private hardware-definition header for the Toshiba PCI Secure Digital Host Controller driver. It centralizes the controller clock constant, PCI configuration offsets, SD/SDIO MMIO register offsets, command/clock/option/status/error bit definitions, IRQ ignore mask, and the `toshsd_host` private state structure used by `toshsd.c`.

## Important APIs and Data Structures

- `HCLK` defines the 33 MHz base clock used by `toshsd.c` to derive MMC bus clocks.
- `SD_PCICFG_*` constants name Toshiba-specific PCI config bytes for clock gating, pin status, power, card detect, slot count, and LED enable.
- `SD_*` and `SDIO_*` constants define MMIO offsets for command, argument, response, status, interrupt masks, clock, transfer length, options, data port, transaction control, and reset.
- Bit masks define command response/data modes, auto/manual CMD12, card status, buffer/error status, and clock/power options.
- `IRQ_DONT_CARE_BITS` masks status bits that the IRQ path intentionally ignores.
- `struct toshsd_host` carries PCI/MMC pointers, a spinlock, active request pointers, an SG iterator, and the mapped MMIO address.

## Control Flow

This header has no standalone execution. `toshsd.c` uses the definitions to initialize PCI config space, reset the controller, set clock/power/bus width, encode commands, filter interrupts, decode errors, move data through `SD_DATAPORT`, and report card-detect/write-protect state. `struct toshsd_host` is allocated as the MMC private data by `devm_mmc_alloc_host()`.

## Dependencies

- The bit macros assume Linux `BIT()` is available through the including C file's headers.
- `struct toshsd_host` depends on PCI, MMC, spinlock, scatterlist iterator, and `void __iomem` types included before or by `toshsd.c`.

## Integration Points

- Included only by the Toshiba PCI SD driver source in this subset.
- The register names mirror the code paths in `toshsd_init()`, `__toshsd_set_ios()`, `toshsd_irq()`, and `toshsd_start_cmd()`.
- The SDIO register base is documented here even though the driver mainly uses it for LED and clock/wait control.

## Risks

- Register comments indicate several unknown or partially understood bits (`UNK6`, `UNK7`, possible gated-clock registers), so changes need hardware validation.
- `IRQ_DONT_CARE_BITS` directly controls which hardware statuses are invisible to the IRQ handler.
- Command response aliases such as R1/R6/R7 sharing values must stay aligned with MMC response encoding in `toshsd_start_cmd()`.
- The header provides no include guard; it is currently safe because it is included once by the C file.

## Test and Build Signals

- Build validation is through `toshsd.c`; missing includes or type dependencies would surface there.
- Runtime validation should confirm every defined status bit used by the C file maps to the expected hardware behavior: card present, write protect, command done, read/write ready, data end, timeout, CRC, and detailed error reporting.

