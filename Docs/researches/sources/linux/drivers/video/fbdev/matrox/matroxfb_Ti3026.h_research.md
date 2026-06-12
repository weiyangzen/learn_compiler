# Research: sources/linux/drivers/video/fbdev/matrox/matroxfb_Ti3026.h

## Purpose
This header exposes the Millennium TVP3026 RAMDAC switch to the Matrox base driver. It is the compile-time link between board detection and the Ti3026 implementation.

## Important APIs and Data Structures
When `CONFIG_FB_MATROX_MILLENIUM` is enabled, the header declares `extern struct matrox_switch matrox_millennium`. The `struct matrox_switch` type comes from `matroxfb_base.h` and contains the low-level `preinit`, `reset`, `init`, and `restore` hooks.

## Control Flow
The header has no runtime control flow. `matroxfb_base.c` includes it and references `matrox_millennium` in Millennium board descriptors; `matroxfb_Ti3026.c` defines and exports that object.

## Dependencies
It includes `matroxfb_base.h` and is guarded by `__MATROXFB_TI3026_H__`. The declaration is gated by `CONFIG_FB_MATROX_MILLENIUM`.

## Integration Points
The base PCI probe path uses the board table to select this switch for Millennium hardware. Once selected, the switch hooks drive RAMDAC and VGA programming through the Ti3026 C file.

## Risks
A Kconfig mismatch between the board table and this declaration would cause unresolved symbols or missing Millennium support. The header intentionally hides all register definitions inside the C file, so other modules should not attempt direct TVP3026 programming through this header.

## Test and Build Signals
Build coverage is successful Millennium-enabled compilation and linkage. Runtime coverage is indirect: Millennium probe must select the switch and complete preinit/reset/init/restore without missing symbol or hook failures.
