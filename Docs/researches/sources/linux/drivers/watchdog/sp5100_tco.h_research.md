# Research: sources/linux/drivers/watchdog/sp5100_tco.h

## Purpose
This header defines the register offsets, bit masks, I/O ports, chipset PM registers, fixed MMIO addresses, and revision constants used by the SP5100/SB800/EFCH TCO watchdog driver.

## Important APIs/data structures
There are no functions or structs. The key definitions are `SP5100_WDT_CONTROL(base)`, `SP5100_WDT_COUNT(base)`, watchdog control bits such as `SP5100_WDT_START_STOP_BIT`, PM I/O ports `SP5100_IO_PM_INDEX_REG` and `SP5100_IO_PM_DATA_REG`, chipset-specific PM register offsets, EFCH fixed MMIO addresses, and `AMD_ZEN_SMBUS_PCI_REV`.

## Control flow
The header has no runtime control flow. Its macros are consumed by `sp5100_tco.c` to calculate MMIO register addresses, decide whether the watchdog fired or is disabled, enable PM decode bits, choose alternate MMIO windows, and distinguish newer EFCH MMIO layouts.

## Dependencies
It includes `<linux/bitops.h>` for `BIT()` and `GENMASK()`. Its definitions assume the including C file provides the chipset selection and actual I/O or MMIO access primitives.

## Integration points
`sp5100_tco.c` is the direct integration point. Any change to these constants affects watchdog address discovery, control writes, bootstatus detection, and watchdog enablement for all supported SP5100/SB800/EFCH families.

## Risks
Incorrect masks or fixed addresses can map the wrong hardware window or alter unrelated PM registers. `EFCH_PM_ACPI_MMIO_PM_SIZE` is only 8 bytes, so users must not read beyond the intended PM register slice. Revision constants drive layout selection and must match PCI revision semantics.

## Test/build signals
Build validation is by compiling `sp5100_tco.c` against this header. Runtime signals are indirect: successful MMIO discovery, decode enabling, start/stop/ping behavior, and correct bootstatus/action bits on supported chipsets.
