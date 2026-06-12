# Research: sources/linux/drivers/video/fbdev/kyro/STG4000VTG.c

## Purpose

This file controls the STG4000 video timing generator and legacy VGA reset path. It disables VGA mode, stops/starts sync generation, and programs horizontal and vertical timing registers for the current Kyro framebuffer mode.

## Important APIs/Data Structures

- `DisableVGA()` toggles the VGA reset bit in `SoftwareReset`.
- `StopVTG()` disables horizontal and vertical sync generation through `DACSyncCtrl`.
- `StartVTG()` enables sync generation through `DACSyncCtrl`.
- `SetupVTG()` consumes `struct kyrofb_info` timing fields such as `XRES`, `YRES`, `HST`, `HBP`, `HFP`, `HTot`, `VST`, `VBP`, `VFP`, `VTot`, `HSP`, and `VSP`.

## Control Flow

Mode setting uses these routines in sequence from `fbdev.c`: stop VTG, disable RAMDAC output, disable VGA, initialize RAMDAC, set up VTG, enable output, then start VTG.

`SetupVTG()` derives border and display-start positions from front porch, back porch, sync start, totals, and visible resolution. It writes three horizontal timing registers, three vertical timing registers, then adjusts sync polarity bits in `DACSyncCtrl` according to the requested H/V polarity signs.

## Dependencies

The file depends on `video/kyro.h`, `STG4000Reg.h`, and `STG4000Interface.h`. It uses STG register access and bit macros, plus the Kyro private timing structure provided through the video header.

## Integration Points

`fbdev.c` supplies timing fields in `kyrofb_set_par()` and calls `SetupVTG()` inside `kyro_dev_video_mode_set()`. `STG4000Ramdac.c` handles pixel format and PLL while this file handles sync/window timing.

## Risks

Timing calculations assume internally consistent porch/sync/total fields. The special 640x480 margin adjustment affects only selected refresh rates and could surprise mode changes. Polarity comments and bit clearing must match hardware semantics exactly. `DisableVGA()` uses a busy delay loop rather than a hardware-ready poll.

## Test/Build Signals

Build signals include successful linkage with `fbdev.c`. Runtime signals include correct sync polarity, stable display start/end positions, no residual VGA output mode after probe, and successful mode switches across the Kyro modelist.
