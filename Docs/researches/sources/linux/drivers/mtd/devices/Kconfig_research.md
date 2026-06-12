# Research: sources/linux/drivers/mtd/devices/Kconfig

## Purpose
This Kconfig file defines selectable options for self-contained MTD device drivers. These drivers do not primarily rely on the map/chip probing stack and include PCI RAM cards, NVRAM, SPI memory chips, block-device-backed MTD, platform flash devices, and DiskOnChip devices.

## Important APIs and Data Structures
- Menu gate: `"Self-contained MTD device drivers"` depends on `MTD != n` and `HAS_IOMEM`.
- Symbols for files in this work item include `MTD_MCHP23K256`, `MTD_MCHP48L640`, `MTD_BCM47XXSFLASH`, `MTD_BLOCK2MTD`, and `MTD_DOCG3`.
- `MTD_DOCG3` selects `BCH`, `BCH_CONST_PARAMS` under conditions, and `BITREVERSE`; it also defines `BCH_CONST_M` and `BCH_CONST_T` defaults when enabled.

## Control Flow
Kconfig controls what objects `drivers/mtd/devices/Makefile` will compile. Each `config` entry declares dependencies, prompt text, and help. Some options add sub-options, such as DataFlash write verify and OTP support, or MTDRAM size and erase-size integer parameters.

## Dependencies
Dependencies include platform and subsystem symbols such as `PCI`, `MACH_DECSTATION`, `SPI_MASTER`, `BCMA_SFLASH`, `MIPS`, `ARM`, `BLOCK`, `PPC_POWERNV`, `AUXILIARY_BUS`, `DRM_I915`, `DRM_XE`, and `ARCH_STI`.

## Integration Points
The Makefile consumes these symbols through `obj-$(CONFIG_...)` lines. Driver source files also rely on selected library support, especially `MTD_DOCG3` needing BCH and bit reversal. User-visible configuration here determines which modules or built-ins are available to platform, SPI, and block subsystems.

## Risks
Incorrect dependencies can expose drivers on unsupported platforms or hide valid compile-test coverage. `MTD_DOCG3` has tight BCH parameter expectations; mismatched configuration can break ECC behavior. Help text describes some drivers as experimental or hardware-specific, which is important for deployment decisions.

## Test and Build Signals
Build signals are Kconfig visibility and successful compilation under selected symbols. Relevant combinations include SPI drivers with `SPI_MASTER`, block2mtd with `BLOCK`, BCM47XX serial flash with BCMA and MIPS/ARM, and DOCG3 with BCH/bitreverse support.
