# Research: sources/linux/drivers/video/fbdev/sis/sis_accel.h

## Purpose
This header defines the low-level 2D acceleration command interface for the SiS fbdev driver. It maps hardware command registers and command bits into macros used by `sis_accel.c` to emit blits, fills, transparency setup, clipping, and engine synchronization.

## Important APIs and Data Structures
Important constants include pattern/register helpers `PATREGSIZE`, `BR(x)`, and `PBR(x)`, command opcodes such as `BITBLT`, `COLOREXP`, `TRANSPARENT_BITBLT`, and `GRADIENT_FILL`, source and pattern selectors such as `SRCVIDEO`, `SRCSYSTEM`, `PATFG`, and `PATMONO`, clipping flags, transparency flags, and 315-series register offsets such as `SRC_ADDR`, `DST_ADDR`, `RECT_WIDTH`, `PAT_FGCOLOR`, `COMMAND_READY`, and `FIRE_TRIGGER`.

The macro API is split into 300-series commands (`SiS300Idle`, `SiS300SetupSRCBase`, `SiS300SetupRect`, `SiS300SetupROP`, `SiS300DoCMD`, and related setup macros) and 315-series commands (`SiS310Idle`, `SiS310SetupSRCBase`, `SiS310SetupRect`, `SiS310SetupROP`, `SiS310DoCMD`, and related setup macros). It also declares `sisfb_initaccel()`, `sisfb_syncaccel()`, `fbcon_sis_sync()`, `fbcon_sis_fillrect()`, and `fbcon_sis_copyarea()`.

## Control Flow
The macros implement command emission inline. Setup macros check `CmdQueLen`, idle the engine if the software queue length is exhausted, write one or more MMIO registers, and decrement the queue count. `SiS300DoCMD` writes the command register and fire trigger through the 300 register block, while `SiS310DoCMD` writes `COMMAND_READY` and `FIRE_TRIGGER`. Idle macros poll hardware status registers multiple times before updating `cmdqueuelength`.

## Dependencies
The macros assume an in-scope variable named `ivideo` pointing to `struct sis_video_info`, valid `ivideo->mmio_vbase`, and MMIO access macros from `sis.h`. Optional `SISFB_USE_SPINLOCKS` support depends on Linux spinlocks and an in-scope `critflags` variable through the `CRIT*` macros. The declarations require Linux fbdev types for `struct fb_info`, `struct fb_fillrect`, and `struct fb_copyarea`.

## Integration Points
`sis_accel.c` consumes this header directly for all hardware command emission. The main driver sees the declared fbcon and internal acceleration functions through this header or `sis.h`. The macros integrate with mode-setting state because pitch, color depth, acceleration depth, base offsets, and queue length are all stored in `struct sis_video_info`.

## Risks
This header uses statement macros with hidden variable dependencies, so misuse outside the expected context can compile incorrectly or produce wrong MMIO writes. The idle loops have no timeout and can spin forever if the hardware stops responding. Queue accounting is manual and must match the number of MMIO writes. Register offsets and packed coordinate formats are hardware-specific; small changes can break both 300 and 315 families differently.

## Test and Build Signals
Build signals include successful compilation of `sis_accel.c` with and without `SISFB_USE_SPINLOCKS`, and with both chip-family Kconfig paths. Runtime signals include correct command queue draining, reliable sync completion, correct screen copies and solid fills, and stable behavior under rapid fbcon scrolling or repeated rectangle operations.
