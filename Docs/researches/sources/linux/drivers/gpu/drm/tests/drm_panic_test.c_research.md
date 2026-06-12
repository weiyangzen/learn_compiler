# Research: sources/linux/drivers/gpu/drm/tests/drm_panic_test.c

## Purpose
This KUnit suite tests DRM panic-screen drawing helpers across framebuffer access methods, sizes, formats, and panic screen variants. It ensures drawing fills memory buffers with expected default colors and that callback-based drawing stays inside bounds.

## Important APIs/data structures
- `struct drm_test_mode` parameterizes width, height, DRM fourcc format, draw callback, and screen name.
- `DRM_TEST_MODE_LIST()` expands common modes for user, kmsg, and optionally QR-code panic screens.
- Tests cover map-backed scanout (`iosys_map`), page-list scanout (`struct page **pages`), and callback scanout (`set_pixel`).
- `drm_panic_check_color_byte()` verifies default black/white byte values only when configured panic colors are the default.

## Control flow
Suite init allocates one `struct drm_scanout_buffer` and sets a panic description. Map tests allocate a vmalloc framebuffer, fill it with `0xa5`, draw, then scan all bytes. Page tests allocate enough pages, initialize each page, draw, and inspect every used byte. Callback tests install `drm_test_panic_set_pixel()`, which asserts x/y are inside framebuffer bounds for every draw call.

## Dependencies
The suite depends on DRM fourcc format metadata, DRM panic drawing APIs, KUnit, vmalloc, page allocation/mapping helpers, and optional `CONFIG_DRM_PANIC_SCREEN_QR_CODE`.

## Integration points
It validates the low-level draw paths used when normal display stacks are unavailable during a panic. The same scanout buffer shape is used by drivers that expose linear mappings, page arrays, or set-pixel callbacks.

## Risks
Color-byte validation is conditional on default Kconfig colors; custom colors reduce this test to coverage of writes/bounds rather than exact color values. The page allocation failure path adjusts `npages`, so off-by-one cleanup bugs would be significant in low-memory test runs.

## Test/build signals
The KUnit suite name is `drm_panic`. Passing parameterized tests signal that panic user/kmsg/QR drawing touches the intended framebuffer memory and callback coordinates remain bounded for XRGB8888, RGB565, and RGB888 formats.
