# Research: sources/linux/drivers/media/i2c/tvp5150_reg.h

## Purpose

This header defines the TVP5150 register map and bit encodings used by `tvp5150.c`. It gives symbolic names for analog input selection, controls, crop timing, video standard selection, chip ID/status, VBI data, interrupt, FIFO, and line-mode registers.

## Important APIs/Data Structures

- Low address range macros cover input source, analog controls, operation mode, miscellaneous output controls, autoswitch, luminance/chrominance processing, brightness, saturation, hue, contrast, and output data rate.
- Crop and timing macros include active video crop start/stop, genlock, horizontal sync start, vertical blanking start/stop, and line-mode ranges.
- `VIDEO_STD_*` macros encode standard selection and autoswitch results for NTSC, PAL variants, NTSC 4.43, and SECAM.
- Status/ID macros cover device ID, ROM version, line count, interrupt status, and five status registers.
- VBI/VDP macros define closed-caption, WSS, VPS, VITC, teletext, FIFO, full-field, pixel alignment, and configuration RAM register addresses.
- Bit macros such as `TVP5150_MISC_CTL_*`, `TVP5150_INT_A_LOCK`, `TVP5150_INT_A_LOCK_STATUS`, and `TVP5150_VDPOE` are used for output gating and interrupt control.

## Control Flow

- This header has no executable control flow. Its constants are consumed by the driver for register reads, writes, regmap range declarations, interrupt handling, standard selection, VBI configuration, and logging.
- Register ranges naturally partition initialization, status polling, and VBI programming paths in `tvp5150.c`.

## Dependencies

- Uses `BIT()` for several bit definitions, so consumers must include Linux bit helpers before or through normal kernel headers.
- It is included directly by `tvp5150.c`; no include guard is present in the file itself, so it relies on conventional single inclusion.

## Integration Points

- `tvp5150.c` depends on these names for all hardware-facing operations.
- The regmap readable/volatile declarations mirror the address regions defined here.
- V4L2 control and VBI handlers map user-visible settings to the register addresses and bit fields in this header.

## Risks

- Incorrect register constants would silently program the wrong hardware address because most writes are simple 8-bit register operations.
- Reserved gaps are documented in comments but not enforced by types, so new driver code must avoid accidental writes to reserved addresses.
- The standard-selection values include both manual and autoswitch encodings; mixing them can break standard detection or force the wrong norm.

## Test/Build Signals

- Build signal: any missing macro usage in `tvp5150.c` is caught at compile time.
- Runtime signal: `tvp5150_log_status()` and advanced debug register access provide indirect validation that these addresses line up with hardware.
