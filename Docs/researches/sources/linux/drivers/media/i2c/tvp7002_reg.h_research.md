# Research: sources/linux/drivers/media/i2c/tvp7002_reg.h

## Purpose

This header defines symbolic register offsets for the TI TVP7002 digitizer. It is the register-address contract used by `tvp7002.c` for default setup, per-mode timing programming, sync detection, output formatting, gain/offset adjustment, power control, and color-space conversion coefficients.

## Important APIs/Data Structures

- HPLL and clamp registers cover feedback dividers, HPLL control/phase, clamp start/width, coast, sync thresholds, and clamp controls.
- Analog and color path macros define fine/coarse gain, offsets, automatic level control, RGB/SOG clamp, ADC setup, YUV coefficient registers, and bandwidth control.
- Sync/status registers include sync detect status, line/frame status, clock-line status, HSYNC/VSYNC widths, and line length tolerance.
- Output/register routing macros include formatter, misc controls, input mux selectors, AVID window, vertical blanking, field-bit offsets, and sync bypass.
- `TVP7002_CHIP_REV` anchors chip revision detection; `TVP7002_PWR_CTL` and `TVP7002_MISC_CTL_*` are important for power/output behavior.

## Control Flow

- This header has no executable flow. `tvp7002.c` sequences these constants through initialization tables, mode-specific tables, detection reads, polarity writes, debug access, and stream control.

## Dependencies

- Pure macro header with no standalone includes.
- Consumed by `tvp7002.c`; register names assume the standard Linux integer and bit environment supplied by the including C file.

## Integration Points

- Per-mode timing tables in `tvp7002.c` are almost entirely composed of these macros.
- DV timing detection reads `TVP7002_L_FRAME_STAT_*` and `TVP7002_CLK_L_STAT_*` to match V4L2 timings.
- Advanced debug access exposes these one-byte registers to V4L2 debug tools.

## Risks

- Register mislabeling breaks hardware programming at compile-clean runtime, since the driver writes literal one-byte values.
- Reserved holes are marked only by comments; new code must preserve the datasheet's reserved areas.
- The header is not guarded, so duplicate inclusion would rely on identical macro definitions rather than include protection.

## Test/Build Signals

- Build signal: compile errors appear if a driver references a missing or renamed macro.
- Runtime signal: successful revision read, supported timing detection, and valid stream output indirectly validate the addresses.
