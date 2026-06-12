# Research: sources/linux/drivers/video/fbdev/via/share.h

## Purpose
`share.h` is a shared register and mode constant header for the VIA fbdev code. It names bit masks, standard VGA register counts, IGA identifiers, depth constants, register indexes, sync/output/state flags, display hardware layout values, and small table structs.

## Important APIs/Data Structures
Important definitions include `BIT0` through `BIT7`, `IGA1`/`IGA2`, `MODE_8BPP`/`MODE_16BPP`/`MODE_32BPP`, register aliases such as `SR*`, `CR*`, and `GR*`, output interface constants, LVDS/TMDS type constants, and output-device bit masks such as `VIA_CRT`, `VIA_DVP1`, and `VIA_LVDS*`. It defines `crt_mode_table` and `io_reg`.

## Control Flow
No logic executes here. The constants direct conditional branches and register programming in `viafbdev.c`, `lcd.c`, `via_modesetting.c`, `viamode.c`, and hardware helpers.

## Dependencies
It includes `via_modesetting.h` for display timing types and assumes Linux integer types are available through the wider driver include stack.

## Integration Points
This file is a common vocabulary between hardware tables, ioctl device masks, procfs output routing, LCD/TMDS code, and CRTC programming.

## Risks
Because many values encode real hardware register indexes and bit meanings, a small edit can break multiple chip generations. Some constants overlap conceptually with ioctl device masks, creating potential confusion between internal output masks and userspace ABI masks.

## Test/Build Signals
Compile failures show missing constants quickly. Functional testing must include output routing via `/proc/viafb/*/output_devices`, LCD/DVI/CRT state changes, and basic mode set on each supported chip family.
