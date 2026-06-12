# Research: sources/linux/drivers/gpu/drm/tests/drm_modes_test.c

## Purpose
This KUnit suite verifies DRM analog TV display-mode generation. It checks generic analog TV mode creation and the inline NTSC/PAL convenience constructors against expected BT.601 timing values.

## Important APIs/data structures
- `struct drm_test_modes_priv` stores a mock `drm_device` and backing fake device.
- `drm_analog_tv_mode()` is tested for NTSC, PAL, and monochrome 576i mode generation.
- `drm_mode_analog_ntsc_480i()` and `drm_mode_analog_pal_576i()` are compared against equivalent generic calls.
- `drm_kunit_add_mode_destroy_action()` is used to tie created modes to KUnit cleanup.

## Control flow
Suite init allocates a fake device and DRM device. Each test creates one or two display modes, registers cleanup actions, and then checks vrefresh, horizontal display, sync start, total pixels/lines, vertical display, and total lines. Inline helper tests compare generated modes with `drm_mode_equal()`.

## Dependencies
The file depends on DRM mode helpers, DRM driver/KUnit helper allocation, KUnit assertions, and `HZ_PER_KHZ` for clock conversion.

## Integration points
The suite verifies mode objects consumed by analog TV connectors and probe helpers. It also supports `drm_probe_helper_test.c`, which expects NTSC/PAL mode constructors to return stable modes for connector mode-list ordering.

## Risks
The expected values encode BT.601 assumptions for 13.5 MHz sampling. Changes to analog mode timing policy, interlace handling, or vrefresh rounding will require synchronized test updates.

## Test/build signals
The KUnit suite name is `drm_modes_analog_tv`. Passing tests signal stable NTSC 480i, PAL 576i, and monochrome 576i timings and equivalence between generic and convenience mode constructors.
