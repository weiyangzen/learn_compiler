# Research: sources/linux/drivers/media/platform/st/sti/Makefile

## Purpose
`drivers/media/platform/st/sti/Makefile` lists STi media-driver subdirectories for Kbuild traversal.

## Important APIs/Data Structures
- `obj-y += bdisp/`
- `obj-y += delta/`
- `obj-y += hva/`
- `obj-y += stm32/`

## Control Flow
Kbuild descends into the listed directories when building the STi media subtree. Each child Makefile controls actual object creation through configuration symbols.

## Dependencies
The file depends on the listed directories and their Kbuild files. The `stm32/` entry is notable because STM32 also appears under the top-level ST Makefile; its presence should be checked against the repository layout and intended traversal.

## Integration Points
This Makefile complements `drivers/media/platform/st/sti/Kconfig`, especially for BDISP, Delta, and HVA. The BDISP child directory builds `bdisp.o` when `CONFIG_VIDEO_STI_BDISP` is enabled.

## Risks
Directory lists that do not match existing paths or the Kconfig hierarchy can cause build failures or unexpected traversal. The `stm32/` entry under `sti/` is a potential maintenance risk if no matching `sti/stm32` directory exists in the tree.

## Test/Build Signals
Run a media driver build that descends into `drivers/media/platform/st/sti/`. Build logs or Kbuild failures will quickly reveal nonexistent child-directory traversal or misaligned subdirectory configuration.
