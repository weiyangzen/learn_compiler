# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_engine_cs.c

## Purpose
This file is the common engine implementation for i915 command streamers. It discovers and initializes engines, applies fuse masks, allocates status pages and breadcrumbs, sets up scheduler/submission backend state, creates pinned kernel contexts, exposes idle/stop/IRQ helpers, and provides detailed diagnostic dumps and hung-request lookup.

## Important APIs/Data Structures
- Engine catalog: `struct engine_info intel_engines[]`.
- Initialization: `intel_engines_init_mmio()`, `intel_engines_init()`, `intel_engine_init_execlists()`, `intel_engine_cleanup_common()`, `intel_engines_release()`, `intel_engines_free()`, and `intel_engine_resume()`.
- Runtime helpers: `intel_engine_stop_cs()`, `intel_engine_cancel_stop_cs()`, `intel_engine_wait_for_pending_mi_fw()`, `intel_engine_is_idle()`, `intel_engines_are_idle()`, IRQ enable/disable, and default submission reset.
- Diagnostics: `intel_engine_dump()`, `intel_engine_dump_active_requests()`, `intel_engine_get_instdone()`, `intel_engine_get_hung_entity()`, and request/ring hexdump helpers.
- Context helpers: `intel_engine_create_pinned_context()`, `intel_engine_destroy_pinned_context()`, `intel_engine_create_virtual()`, and `xehp_enable_ccs_engines()`.

## Control Flow
MMIO init prunes the platform engine mask based on media, compute, GSC, and DG2 CCS policy, assigns logical IDs, allocates engine objects, initializes properties, and records capabilities. Full engine init chooses GuC, execlists, or ring submission, runs common setup, backend setup, creates pinned kernel/bind contexts, measures breadcrumb size, and registers the UABI engine. Runtime stop sets `STOP_RING`, optionally disables prefetch, waits for `MODE_IDLE`, and checks ring head/tail. Dumps sample engine state, active requests, registers, HWSP, breadcrumbs, and scheduler state.

## Dependencies
- Broad GT stack: requests, contexts, rings, breadcrumbs, PM, reset, workarounds, command parser, execlists, GuC submission, uncore MMIO, GT fuse registers, and DRM printing.

## Integration Points
- Owns `intel_engine_cs` object creation and common fields used by every submission backend.
- Breadcrumbs, heartbeat, PM, context pinning, TLB invalidation, and debugfs/error capture all depend on this common setup.
- UABI engine registration exposes initialized engines to userspace.

## Risks
- Engine mask/fuse logic must match platform hardware; incorrect pruning exposes nonexistent engines or hides usable ones.
- Status-page placement has legacy hardware restrictions.
- TLB invalidation register selection intentionally avoids broad "newer than" matching to force platform review.
- Diagnostic paths run during hangs and must tolerate inconsistent hardware state.

## Test/Build Signals
- `ALLOW_ERROR_INJECTION(intel_engines_init_mmio, ERRNO)` supports failure testing.
- Includes `mock_engine.c`, `selftest_engine.c`, and `selftest_engine_cs.c` under selftest builds.
- Many `GEM_BUG_ON()`, `drm_WARN_ON()`, and `gt_WARN_ONCE()` checks validate tables, masks, context sizes, and register mappings.
