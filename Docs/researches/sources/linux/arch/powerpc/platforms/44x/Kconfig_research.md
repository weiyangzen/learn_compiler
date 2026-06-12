# Research: sources/linux/arch/powerpc/platforms/44x/Kconfig

## Purpose
Defines Kconfig options for PowerPC 44x/47x boards, SoC feature selections, and a small set of 44x-specific workarounds.

## Important APIs/Data Structures
- Board symbols such as `EBONY`, `CANYONLANDS`, `FSP2`, `AKEBONO`, `SAM440EP`, `WARP`, `ISS4xx`.
- Shared feature toggles: `PPC44x_SIMPLE`, `PPC4xx_GPIO`, `PPC_47x`.
- SoC capability selectors: `440EP`, `460EX`, `460SX`, `476FPE`, `APM821xx`, and erratum symbol `IBM440EP_ERR42`.

## Control Flow
- Not executable code; Kconfig dependency and `select` relationships determine which source files and subsystems are compiled.
- Board symbols pull in matching CPU-family capabilities, PCI/MSI support, I2C, EMAC variants, or default image formats.

## Dependencies
- Depends on generic architecture symbols such as `44x`, `PPC_BOOK3S_32`, `IBM_EMAC`, `USB_SUPPORT`.
- Consumed by the platform `Makefile` and wider kernel Kconfig.

## Integration Points
- Governs inclusion of nearly every file in `platforms/44x`.
- Encodes policy decisions such as when to enable PCIe, HSTA MSI, SWIOTLB, or board-specific RTC/USB/I2C support.

## Risks
- Incorrect `select` chains can create silent platform misconfiguration or missing drivers.
- Some symbols imply hardware assumptions, for example forcing PCI or default image formats.

## Test/Build Signals
- Build signal is whether menu selections pull in the expected objects in `platforms/44x/Makefile`.
- Runtime signal is platform boot success with the board-specific drivers enabled by each symbol.
