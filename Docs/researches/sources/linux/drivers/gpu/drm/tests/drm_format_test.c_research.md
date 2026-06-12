# Research: sources/linux/drivers/gpu/drm/tests/drm_format_test.c

## Purpose

This file tests core DRM format metadata helpers. It verifies block width, block height, and minimum pitch calculations for invalid inputs, one-plane RGB formats, two-plane NV12, three-plane YUV422, and tiled formats.

## Important APIs and Data Structures

- The tested APIs are `drm_format_info()`, `drm_format_info_block_width()`, `drm_format_info_block_height()`, and `drm_format_info_min_pitch()`.
- The file uses DRM FourCC constants including `DRM_FORMAT_XRGB4444`, `DRM_FORMAT_NV12`, `DRM_FORMAT_YUV422`, `DRM_FORMAT_X0L0`, `DRM_FORMAT_RGB332`, `DRM_FORMAT_RGB888`, `DRM_FORMAT_ABGR8888`, and `DRM_FORMAT_X0L2`.
- No custom fixture data structures are used; every test obtains a `const struct drm_format_info *` and checks helper return values directly.

## Control Flow

The suite separates block-width, block-height, and minimum-pitch behavior. Invalid tests pass a NULL format info pointer and out-of-range plane indexes and expect zero. Plane-count tests fetch known format descriptors and assert valid plane indexes return expected block dimensions while invalid indexes return zero. Minimum-pitch tests check zero width, invalid planes, representative common widths, odd widths, and near-`UINT_MAX` widths for 8, 16, 24, and 32 bpp formats, NV12 chroma pitch scaling, three-plane YUV scaling, and tiled format pitch.

## Dependencies

The file includes KUnit and `drm/drm_fourcc.h`. It depends on the global DRM format info table reachable through `drm_format_info()`.

## Integration Points

Format metadata helpers feed framebuffer validation, plane setup, pitch checks, and memory-size calculations across DRM drivers. These tests protect the shared contract for plane indexing, chroma subsampling pitch, block/tile dimensions, and 64-bit pitch return values for very large widths.

## Risks

Expectations are tightly tied to the current DRM format info table. Adding or changing block geometry, plane definitions, or pitch rules for these formats can break tests even if callers are updated. The tests cover selected representative formats rather than every FourCC entry.

## Test and Build Signals

The suite is named `drm_format` and is registered with `kunit_test_suite()`. Build success requires the DRM FourCC format info declarations. Runtime signals are exact integer results for 18 KUnit cases covering block width, block height, and minimum pitch.
