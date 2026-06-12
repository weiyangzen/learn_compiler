# Research: sources/linux/drivers/gpu/drm/drm_atomic_helper.c

## Purpose
`drm_atomic_helper.c` is the core helper implementation for DRM atomic modeset validation and commit. It supplies default `atomic_check` and `atomic_commit` behavior, helper stages that drivers can compose individually, legacy KMS wrappers implemented on top of atomic state, suspend/resume helpers, and page-flip compatibility entry points.

## Important APIs/Data Structures
- `drm_atomic_helper_check_modeset()` validates connector-to-CRTC routing, encoder selection, clone compatibility, mode validity, bridge checks, and mode fixups.
- `drm_atomic_helper_check_planes()` validates changed plane states, sets `planes_changed`, checks damage clips, and invokes plane/CRTC helper `atomic_check` callbacks.
- `drm_atomic_helper_check()` runs the standard modeset, optional zpos normalization, plane check, async cursor upgrade, and self-refresh state alteration sequence.
- Commit-stage helpers include `drm_atomic_helper_commit_modeset_disables()`, `drm_atomic_helper_commit_planes()`, `drm_atomic_helper_commit_modeset_enables()`, `drm_atomic_helper_commit_hw_done()`, and `drm_atomic_helper_commit_cleanup_done()`.
- Nonblocking commit tracking is built around `struct drm_crtc_commit`, `commit_list`, `flip_done`, `hw_done`, and `cleanup_done`.
- Plane resource lifecycle APIs include `drm_atomic_helper_prepare_planes()`, `drm_atomic_helper_unprepare_planes()`, and `drm_atomic_helper_cleanup_planes()`.
- Legacy wrappers include `drm_atomic_helper_update_plane()`, `drm_atomic_helper_disable_plane()`, `drm_atomic_helper_set_config()`, `drm_atomic_helper_page_flip()`, and `drm_atomic_helper_page_flip_target()`.

## Control Flow
The validation path first detects CRTC mode, active, and enable changes, then resolves encoder conflicts and connector routing. Routing selects `atomic_best_encoder`, `best_encoder`, or a single encoder, updates encoder masks, may steal encoders already represented in the state, and rejects incompatible CRTC/encoder combinations. A modeset pulls in affected connectors and planes, checks valid clones, adds bridge states, calls `mode_valid()` across encoder/bridge/CRTC paths, and finally runs bridge, encoder, and CRTC mode fixups.

The default commit path calls `drm_atomic_helper_setup_commit()`, prepares plane and writeback resources, waits for fences in blocking commits, swaps staged state into live object pointers, and either queues `commit_work` or runs `commit_tail()` directly. The tail waits for fences and earlier dependencies, runs the driver-specific `atomic_commit_tail` or the default tail, updates self-refresh timing, signals cleanup, and drops the atomic state. The default hardware tail disables modeset outputs, commits planes, enables outputs, fakes vblank where needed, signals hardware completion, waits for vblank, and cleans up old plane framebuffers.

## Dependencies
This file depends on DRM atomic, UAPI, blend, bridge, colorop, damage, framebuffer, GEM plane, panic, self-refresh, vblank, and writeback helpers. It also uses Linux `dma_fence` for synchronization and `ktime` for commit timing. Internal dependencies include `drm_crtc_helper_internal.h` and `drm_crtc_internal.h`.

## Integration Points
Drivers can install `drm_atomic_helper_check()` and `drm_atomic_helper_commit()` as their mode config callbacks, or use the smaller stage helpers in custom commit flows. The file calls driver hooks from `drm_connector_helper_funcs`, `drm_encoder_helper_funcs`, `drm_crtc_helper_funcs`, `drm_plane_helper_funcs`, and `drm_mode_config_helper_funcs`. It integrates with bridge chains through `drm_atomic_bridge_chain_*()`, with writeback connectors through writeback job helpers, with vblank/event delivery through CRTC commit completions, and with legacy APIs by translating old `set_config`, plane update/disable, suspend/resume, and page-flip requests into atomic state commits.

## Risks
Commit ordering is subtle: drivers must signal `hw_done` and `cleanup_done` at the right time or later commits can stall or time out. Nonblocking commits can return `-EBUSY` when userspace gets ahead of in-flight commits, while blocking paths can be interrupted when waiting before the swap. Plane callbacks must be matched with resource cleanup paths, especially when `prepare_fb`, `begin_fb_access`, or writeback preparation fails partway through. Modeset validation may need to be rerun if driver `atomic_check` code sets `mode_changed`. Async updates are intentionally narrow and currently only support a single plane without modesets or fences.

## Test/Build Signals
Build signals should include compiling DRM helpers with drivers that use default atomic check/commit callbacks. Runtime validation should cover atomic modesets, connector rerouting, encoder conflicts, plane-only commits, async cursor/page flips, nonblocking commits, explicit/implicit fence waits, writeback jobs, suspend/resume restore, vblank-disabled devices using fake vblank, and unload/shutdown paths that disable all CRTCs.
