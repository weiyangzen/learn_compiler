# Research: sources/linux/drivers/gpu/drm/msm/msm_atomic_trace.h

## Purpose
Defines Linux tracepoints for msm DRM atomic commit timing and async flush stages.

## Important APIs and Data Structures
The file declares `TRACE_SYSTEM drm_msm_atomic` and seven `TRACE_EVENT`s: `msm_atomic_commit_tail_start`, `msm_atomic_commit_tail_finish`, `msm_atomic_async_commit_start`, `msm_atomic_async_commit_finish`, `msm_atomic_wait_flush_start`, `msm_atomic_wait_flush_finish`, and `msm_atomic_flush_commit`. Event payloads are `async` plus `crtc_mask` for commit-tail events, and `crtc_mask` for the others.

## Control Flow
This header is included normally by users such as `msm_atomic.c` to emit trace calls. It also includes `<trace/define_trace.h>` after setting `TRACE_INCLUDE_PATH`, so exactly one C file can define `CREATE_TRACE_POINTS` to instantiate the tracepoint objects.

## Dependencies
Depends on the kernel tracepoint infrastructure and include path layout matching `../../drivers/gpu/drm/msm`. It assumes `u32` and `bool` fields are available through included kernel headers.

## Integration Points
`msm_atomic.c` calls these tracepoints around commit tail, async commit, flush, and wait phases. `msm_atomic_tracepoints.c` instantiates them for linker visibility.

## Risks
`TRACE_INCLUDE_PATH` is relative to the kernel trace generation expectations; moving the file requires updating it. Event ABI names are visible to tracing tools, so renames can break scripts. Payloads are intentionally small; diagnosing deeper issues still requires correlating with DRM/KMS logs.

## Test and Build Signals
Build success verifies tracepoint generation. Runtime validation can use ftrace/perf to enable `drm_msm_atomic:*` events and confirm commit paths emit paired start/finish events with expected CRTC masks.
