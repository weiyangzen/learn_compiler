# Research: sources/linux/drivers/gpu/drm/i915/display/skl_watermark.h

## Purpose

This header declares the public interface for Skylake-and-newer watermark, SAGV, DBUF, DDB, IPC, and prefill helpers. It is the boundary between the watermark implementation and the rest of the i915 display atomic pipeline.

## Important APIs/Data Structures

- SAGV APIs: `intel_sagv_pre_plane_update()`, `intel_sagv_post_plane_update()`, `intel_crtc_can_enable_sagv()`, and `intel_has_sagv()`.
- DBUF/DDB APIs: `intel_enabled_dbuf_slices_mask()`, `skl_ddb_dbuf_slice_mask()`, `skl_ddb_allocation_overlaps()`, `intel_atomic_get_dbuf_state()`, `intel_dbuf_num_enabled_slices()`, `intel_dbuf_num_active_pipes()`, `intel_dbuf_init()`, and DBUF update hooks.
- Watermark APIs: `intel_wm_state_verify()`, `skl_wm_crtc_disable_noatomic()`, `skl_wm_plane_disable_noatomic()`, `skl_wm_init()`, `skl_plane_wm_level()`, `skl_plane_trans_wm()`, `skl_plane_relative_data_rate()`, `skl_wm0_prefill_lines_worst()`, and `skl_wm0_prefill_lines()`.
- IPC/debug APIs: `skl_watermark_ipc_init()`, `skl_watermark_ipc_update()`, `skl_watermark_ipc_enabled()`, `skl_watermark_debugfs_register()`, and `skl_watermark_max_latency()`.
- It forward-declares `struct intel_atomic_state`, `struct intel_crtc`, `struct intel_crtc_state`, `struct intel_dbuf_state`, `struct intel_display`, `struct intel_plane`, `struct intel_plane_state`, `struct skl_ddb_entry`, `struct skl_pipe_wm`, and `struct skl_wm_level`.

## Control Flow

The header has no runtime logic. It defines callable hooks used during display initialization, atomic check, pre-plane update, post-plane update, noatomic disable, debugfs registration, and hardware verification.

## Dependencies

It includes only `<linux/types.h>` and relies on forward declarations. Implementations live in `skl_watermark.c`; register-level dependencies are separated into `skl_watermark_regs.h` and, for plane watermark registers, `skl_universal_plane_regs.h`.

## Integration Points

- Atomic commit code calls the SAGV and DBUF pre/post update hooks around plane programming.
- Plane creation/check/update code uses relative data-rate and selected watermark helpers.
- Hardware state verification calls `intel_wm_state_verify()` after commits.
- Display initialization calls `intel_dbuf_init()`, `skl_watermark_ipc_init()`, and `skl_wm_init()`.
- Debugfs setup calls `skl_watermark_debugfs_register()`.

## Risks

- Many declarations expose opaque state (`intel_dbuf_state`, `skl_pipe_wm`, `skl_wm_level`) whose layout is elsewhere; callers must not infer structure internals from this header.
- Pre/post update ordering matters. Calling DBUF, MBUS, or SAGV hooks out of sequence can cause underruns or stale hardware programming.
- `skl_plane_wm_level()` may select SAGV WM0 depending on pipe state, so consumers must use it instead of indexing `wm[0]` directly when programming selected hardware state.

## Test/Build Signals

- Build signal is that consumers compile with only this header and their own needed type definitions.
- Runtime signals are produced by the implementation: successful atomic checks, DBUF/SAGV transitions, watermark verification, and debugfs status.
- No build or test command was run for this documentation-only research item.
