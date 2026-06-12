# Research: sources/linux/drivers/gpu/drm/i915/gem/selftests/i915_gem_client_blt.c

## Purpose
This live selftest validates client-visible tiled blits on i915 copy engines. It checks that data survives BLT copies between linear, X, and Y-style client tiling layouts, including simulated GTT eviction and rebinding at different offsets.

## Important APIs/Data Structures
`enum client_tiling` names the supported layouts. `struct blit_buffer` records a VMA, start pattern, and tiling mode; `struct tiled_blits` owns the engine context, three test buffers, a scratch buffer, batch VMA, alignment, hole address, width, and height. Important helpers include `linear_x_y_to_ftiled_pos()`, `fastblit_supports_x_tiling()`, `prepare_blit()`, `tiled_blit()`, `verify_buffer()`, `pin_buffer()`, `tiled_blits_create()`, `tiled_blits_prepare()`, and `tiled_blits_bounce()`.

## Control Flow
The exported `i915_gem_client_blt_live_selftests()` skips wedged GTs and runs `igt_client_tiled_blits()`. That routine requires Gen4 or newer and rejects problematic bit-17 swizzling. It walks copy engines via `intel_engine_lookup_user()`, creates a `tiled_blits` fixture, initializes source data, performs staged blits through batch buffers, repositions buffers to mimic eviction, and verifies the final contents against tiled-offset computations.

## Dependencies
The file depends on GT context, engine user lookup, engine MMIO register definitions, GPU commands, display device detection for modern fast-blit X tiling support, LMEM object creation, `igt_gem_utils`, mock DRM file support, random helpers, and huge GEM object helpers.

## Integration Points
It integrates with the live selftest runner and copy engine BLT command emission. It exercises VMA pinning at chosen GTT addresses, batch submission through `intel_context`, object placement in system or local memory, and tiling layout knowledge used by client copy paths.

## Risks
The hand-coded tiling position math is platform-sensitive. Fast blit support differs by graphics generation and display availability. Swizzling quirks can make sub-page address predictions invalid, so the test has explicit skip logic. Any mismatch between BLT command setup and verification layout may appear as data corruption.

## Test/Build Signals
Build signals include availability of BLT command macros and engine/context APIs. Runtime pass signals are successful live subtest execution on supported copy engines, no `verify_buffer()` mismatches, and clean skips on pre-Gen4, wedged GTs, unsupported fast-blit X tiling, or bad swizzling configurations.
