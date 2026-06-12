# Research: sources/linux/drivers/media/platform/qcom/camss/camss-format.h

## Purpose
This header defines the common CAMSS ISP format metadata contract and declares the helper functions implemented by `camss-format.c`.

## Important APIs/Data Structures
`PER_PLANE_DATA()` is a convenience initializer for per-plane horizontal subsampling, vertical subsampling, and stored bits-per-pixel fields. `struct fract` stores a small numerator/denominator pair. `struct camss_format_info` ties one media-bus code to one V4L2 memory pixel format and describes its bus bpp, plane count, subsampling, and storage bpp. `struct camss_formats` wraps a static table pointer and count.

## Control Flow
The header has no executable control flow. It shapes how format tables are initialized and how callers invoke `camss_format_get_bpp()`, `camss_format_find_code()`, and `camss_format_find_format()`.

## Dependencies
It includes `linux/types.h` for fixed-width integer types. The declared helpers depend on callers providing valid table pointers and counts.

## Integration Points
The structures are intended for CAMSS blocks that need to negotiate between V4L2 media-bus formats and memory formats, especially VFE/capture-side code. The helper prototypes make the shared implementation available without forcing hardware-version files to duplicate table scanning.

## Risks
The arrays in `struct camss_format_info` are fixed at three planes, so adding a format with more planes would require a contract change. `PER_PLANE_DATA()` is an initializer macro and can be misused if the caller supplies invalid denominators or a plane index outside the fixed arrays.

## Test/Build Signals
Compile-time users should fail if they provide incompatible initializers or use missing helper prototypes. Functional validation comes from format negotiation tests that confirm plane counts, bpp values, and fallback selection match each SoC table.
