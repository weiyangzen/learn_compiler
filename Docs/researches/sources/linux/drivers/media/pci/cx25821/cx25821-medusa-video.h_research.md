# Research: sources/linux/drivers/media/pci/cx25821/cx25821-medusa-video.h

## Purpose
Defines Medusa video procamp ranges and default user-control values.

## Important APIs/data structures
- Includes `cx25821-medusa-defines.h`.
- `VIDEO_PROCAMP_MIN` and `VIDEO_PROCAMP_MAX` define the V4L2-facing range 0-10000.
- Signed and unsigned byte min/max constants define Medusa register-space ranges.
- Defaults are sharpness 50, saturation 5000, brightness 6200, contrast 5000, and hue 5000.

## Control flow
No executable flow. The constants guide validation and range mapping in `cx25821-medusa-video.c` and V4L2 control creation in `cx25821-video.c`.

## Dependencies
Depends only on the Medusa defines header and preprocessor constants.

## Integration points
The implementation maps V4L2 procamp control values into byte-sized Medusa register fields using these ranges. The video registration code mirrors several default values when creating V4L2 controls.

## Risks
Defaults are duplicated in the video registration file rather than referenced from this header, so future changes can drift. The sharpness default is defined but not used by the listed implementation.

## Test/build signals
Compilation validates constants. Runtime validation is visible through default V4L2 control values and Medusa register writes in response to control updates.
