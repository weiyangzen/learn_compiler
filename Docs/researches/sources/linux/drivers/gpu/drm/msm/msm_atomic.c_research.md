# Research: sources/linux/drivers/gpu/drm/msm/msm_atomic.c

## Purpose
Provides msm-specific DRM atomic check and commit-tail handling, including vblank management, commit locking per CRTC, async single-CRTC update scheduling, and tracepoint instrumentation.

## Important APIs and Data Structures
Public functions are `msm_atomic_check()`, `msm_atomic_commit_tail()`, `msm_atomic_init_pending_timer()`, and `msm_atomic_destroy_pending_timer()`. It uses `struct msm_kms` callbacks (`enable_commit`, `disable_commit`, `prepare_commit`, `flush_commit`, `wait_flush`, `complete_commit`, `check_mode_changed`), `struct msm_pending_timer`, per-CRTC `commit_lock`, and `pending_crtc_mask`.

## Control Flow
`msm_atomic_check()` marks CTM property add/remove as a modeset and delegates KMS-specific mode-change checks before `drm_atomic_helper_check()`. `msm_atomic_commit_tail()` computes the affected CRTC mask, determines if the update is async-capable, enables commit, waits for prior flushes under CRTC locks, prepares state, applies DRM helper plane/modeset updates, then either schedules an hrtimer-backed async flush just before vblank or performs the synchronous flush/wait/complete path. Async timer work calls `msm_atomic_async_commit()` for one CRTC, which locks, flushes, waits, completes, and clears the pending bit.

## Dependencies
Depends on DRM atomic helpers, DRM vblank helpers, msm KMS callback contracts, `msm_hrtimer_work`, per-CRTC commit locks, and tracepoints from `msm_atomic_trace.h`.

## Integration Points
The DRM driver sets this commit tail through msm KMS initialization outside this subset. KMS backends provide the hardware-specific callbacks, while CRTC vblank state supplies page-flip timing. The async path integrates with cursor/async updates from DRM core and uses per-CRTC high-priority kthread workers.

## Risks
Async commits are limited to one active CRTC with no connector changes or modesets; incorrect eligibility could race with full commits. Lock ordering uses CRTC index nesting and reverse unlock, so changes must preserve ordering. If `drm_crtc_next_vblank_start()` fails, the path falls back to synchronous commit. Pending async work is folded into later synchronous commits via `pending_crtc_mask` clearing. Vblank get/put only happens for active CRTCs.

## Test and Build Signals
Build requires DRM atomic and msm KMS definitions. Runtime validation should cover normal modesets, plane-only updates, legacy cursor async updates, fallback when next vblank timing is unavailable, trace events for start/finish/flush/wait, and absence of deadlocks under multi-CRTC commits.
