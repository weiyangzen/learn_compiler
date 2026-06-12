# Research: sources/linux/drivers/media/platform/st/Makefile

## Purpose
`drivers/media/platform/st/Makefile` connects STMicroelectronics media platform subdirectories to the kernel build system.

## Important APIs/Data Structures
- `obj-y += sti/bdisp/`
- `obj-y += sti/delta/`
- `obj-y += sti/hva/`
- `obj-y += stm32/`

## Control Flow
Kbuild descends into each listed subdirectory as part of the ST media platform build. Object inclusion inside each subdirectory is then controlled by that subdirectory’s own Makefile and Kconfig symbols.

## Dependencies
The Makefile depends on the listed directories and their local Makefiles. It relies on Kbuild’s recursive `obj-y` directory traversal semantics.

## Integration Points
This is the build-system counterpart to `drivers/media/platform/st/Kconfig`. It ensures that configured STI BDISP/Delta/HVA and STM32 drivers can be compiled after their Kconfig symbols are selected.

## Risks
The file currently descends into STI components individually and into `stm32/`; any mismatch with the Kconfig hierarchy can produce visible config options that do not build, or build directories that have no exposed symbols. Duplicate traversal must be avoided at higher levels.

## Test/Build Signals
Build validation is selecting ST media drivers and confirming Kbuild enters the expected subdirectories. `make drivers/media/platform/st/` or an allmodconfig-style media build should exercise this file.
