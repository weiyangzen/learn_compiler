# Research: sources/linux/drivers/staging/media/atomisp/pci/camera/util/interface/ia_css_util.h

## Purpose
Declares validation and classification utilities for CSS stream/frame configuration.

## Important APIs/Data Structures
Declares errno conversion, VF info validation, input validation, resolution checks, resolution comparisons, input-format bit-depth lookup, and RAW/YUV format classifiers. Uses `ia_css_frame_info`, `ia_css_stream_config`, `ia_css_resolution`, and `atomisp_input_format`.

## Control Flow
No executable flow in the header. It defines shared validation contracts used before binary descriptor and stream creation.

## Dependencies
Depends on `<linux/errno.h>`, `ia_css_err.h`, `type_support.h`, `ia_css_frame_public.h`, `ia_css_stream_public.h`, and `ia_css_stream_format.h`.

## Integration Points
Used by CSS pipe utilities and descriptor construction to reject unsupported stream/frame combinations early.

## Risks
The utility layer encodes policy such as which RAW formats are ISP inputs versus copy-only formats; stale policy can reject or misconfigure valid sensors.

## Test/Build Signals
Compilation verifies CSS public type compatibility. Runtime signals include expected `-EINVAL` on bad dimensions/formats and successful validation for supported sensors.
