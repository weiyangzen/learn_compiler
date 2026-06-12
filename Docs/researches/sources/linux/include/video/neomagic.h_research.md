# Research: sources/linux/include/video/neomagic.h

## Purpose
`neomagic.h` defines NeoMagic framebuffer register bits, MMIO structures, chip IDs, and private driver state. It supports blitter, cursor, VGA state preservation, panel configuration, and PCI variant handling.

## Important APIs/Data Structures
Top-level macros define blitter status/control bits, mode-depth/resolution encodings, cursor register offsets and enable bits, sync suppression bits, PCI chip IDs, MMIO size, and extended register limits. Under `__KERNEL__`, `Neo2200` maps volatile MMIO blitter/page registers. `struct neofb_par` stores saved VGA register state, extended NeoMagic panel/register fields, VCLK programming fields, write-combining cookie, MMIO base, cursor state, `Neo2200` MMIO pointer, panel dimensions, feature flags, and palette. `biosMode` maps BIOS mode resolution to mode value.

## Control Flow
Driver probe identifies the PCI chip, maps MMIO, initializes `neofb_par`, saves VGA/extended register state, programs panel and VCLK settings, and uses the blitter/cursor register macros for acceleration and hardware cursor control. Debug logging goes through `DBG()` when `NEOFB_DEBUG` is enabled.

## Dependencies
Kernel-only sections require `printk`, `KERN_DEBUG`, `__u32`, `u8`, `__iomem`, and `struct vgastate` from the including context. Public macros above `__KERNEL__` are plain constants.

## Integration Points
The header integrates with PCI device matching, fbdev mode setting, VGA save/restore, hardware cursor support, and Neo2200 blitter acceleration. The palette and panel-size fields connect fbdev color and fixed-panel mode handling.

## Risks
Much of the private state mirrors hardware registers; wrong save/restore ordering can break display resume. `Neo2200` is volatile and MMIO-specific, so normal memory assumptions are unsafe. Some comments indicate technical debt such as `cursorPad` "Must die", showing fragile cursor-memory handling.

## Test/Build Signals
Build signals are successful compilation of neofb with `__KERNEL__` definitions available. Runtime signals include correct chip detection, panel/native resolution handling, mode set, cursor enable/position/color operations, blitter completion without busy hangs, and clean VGA state restoration.
