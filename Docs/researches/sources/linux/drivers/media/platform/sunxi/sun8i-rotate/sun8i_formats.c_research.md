# Research: sources/linux/drivers/media/platform/sunxi/sun8i-rotate/sun8i_formats.c

## Purpose
This file defines the DE2 rotate driver's supported V4L2 pixel formats and implements format lookup/enumeration helpers.

## Important APIs/Data Structures
The core data is `rotate_formats`, an array of `struct rotate_format` entries mapping V4L2 fourcc codes to hardware format codes, plane counts, bytes-per-pixel values, chroma subsampling, and flags. Exported helpers are `rotate_find_format` and `rotate_enum_fmt`.

## Control Flow
`rotate_find_format` linearly searches by fourcc. `rotate_enum_fmt` walks the table and optionally filters capture/destination formats by `ROTATE_FLAG_OUTPUT`, returning the requested enumeration index.

## Dependencies
It depends on `sun8i-formats.h` and hardware format constants from `sun8i-rotate.h`.

## Integration Points
`sun8i_rotate.c` uses this table to validate user formats, compute pitches and image sizes, select destination formats, and program hardware format fields.

## Risks
Not every input format is allowed as a capture format; userspace sees a filtered destination set. Comments note hardware formats not included in the array. Mistakes in subsampling or bytes-per-pixel metadata directly corrupt buffer layout calculations.

## Test/Build Signals
Build signals are successful exported helper linkage. Runtime signals include correct format enumeration counts and correct sizeimage/pitch for RGB, packed YUV, semi-planar, and planar YUV formats.
