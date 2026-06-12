# Research: sources/linux/drivers/gpu/drm/tests/drm_sysfb_modeset_test.c

## Purpose
This KUnit suite tests `drm_sysfb_build_fourcc_list()`, which prepares the DRM format list used for system framebuffer handoff/modeset helpers. It verifies default insertion, duplicate removal, and alpha-to-non-alpha format conversion.

## Important APIs/data structures
- `struct sysfb_build_fourcc_list_case` parameterizes input native fourccs, input count, expected output array, and expected count.
- Test cases cover no native formats, XRGB8888 as native, duplicate removal, conversion from alpha formats to equivalent X formats, and mixed random formats.
- `TEST_BUF_SIZE` fixes both input and output arrays at 50 entries.

## Control flow
Each parameterized test allocates a fake device and DRM device, calls `drm_sysfb_build_fourcc_list()` with the case input, then compares the returned count and the entire output buffer against the expected array.

## Dependencies
The suite depends on KUnit, DRM fourcc definitions, DRM KUnit helper allocation, and the local sysfb helper header `../sysfb/drm_sysfb_helper.h`.

## Integration points
The tested helper sits between system framebuffer discovery and DRM device format exposure. The expected output policy ensures XRGB8888 is available as a fallback and that alpha-capable native formats are converted to opaque equivalents when needed.

## Risks
The duplicate-removal case declares more initialized formats than its `native_fourccs_size` consumes, so only the first 11 entries participate. Because the assertion compares the full fixed-size output buffer, any helper change that leaves stale data beyond the returned count can fail the test.

## Test/build signals
The KUnit suite name is `drm_sysfb_modeset_test`. Passing tests signal stable fourcc list construction for empty, duplicate-heavy, alpha-format, and mixed-format inputs.
