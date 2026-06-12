# Research: sources/linux/drivers/accel/ivpu/ivpu_jsm_msg.c

## Purpose
`ivpu_jsm_msg.c` is the host-side request wrapper layer for the IVPU JSM protocol. It translates driver operations into `struct vpu_jsm_msg` requests, sends them over the appropriate IPC channel, and returns decoded outputs or errors to callers.

## Important APIs/data structures
- `ivpu_jsm_msg_type_to_str()` maps `enum vpu_ipc_msg_type` values to readable names used by logs and tracepoints.
- Request helpers cover doorbell management, heartbeat queries, engine reset/preempt, dynamic debug control, trace configuration, SSID release, hardware-scheduling command queue control, metric streaming, DCT power control, and state dump.
- All requests use `struct vpu_jsm_msg` and payload unions from `vpu_jsm_api.h`.
- Most helpers rely on `ivpu_ipc_send_receive()`, while a few sensitive flows use `ivpu_ipc_send_receive_internal()` or `ivpu_ipc_send_and_wait()`.

## Control flow
- Each helper constructs a zero-initialized request with a single `.type`, fills the relevant payload fields, submits it, then optionally extracts response fields.
- Engine-facing helpers validate `engine == VPU_ENGINE_COMPUTE` before issuing firmware commands.
- `ivpu_jsm_reset_engine()` and `ivpu_jsm_hws_resume_engine()` escalate to `ivpu_pm_trigger_recovery()` if firmware fails the command.
- Metric-streamer helpers have additional semantic checks: `update` rejects overflow when firmware reports more bytes than the supplied buffer, and `info` rejects zero sample size.
- `ivpu_jsm_pwr_d0i3_enter()` honors a workaround flag, requests a reply on the generic command channel, then waits for hardware idle after the response.

## Dependencies
- IPC transport from `ivpu_ipc.h`.
- Device and timeout state from `ivpu_drv.h` and `ivpu_hw.h`.
- Recovery escalation through `ivpu_pm.h`.
- Protocol schema from `vpu_jsm_api.h`.

## Integration points
- `ivpu_job.c` uses this file for queue creation/registration, engine reset, and queue scheduling properties.
- `ivpu_pm.c` uses heartbeat, state-dump, D0i3, and DCT helpers during power transitions and hang handling.
- `ivpu_ms.c` uses the metric-streamer helpers for start/update/stop/info.
- `ivpu_trace.h` uses `ivpu_jsm_msg_type_to_str()` in JSM trace events.

## Risks
- Request/response type mismatches are easy to introduce because each helper manually pairs a request type with an expected reply type.
- Several functions accept pointers for decoded outputs; callers must pass non-NULL storage when the helper expects to write results.
- Recovery policy is asymmetric: some failures only log, while engine reset/resume failures force device recovery.
- The protocol wrappers assume firmware and header versions stay compatible with payload layouts declared in `vpu_jsm_api.h`.

## Test/build signals
- Build signal: this file exercises most JSM protocol constants, so header/version drift usually surfaces here first.
- Runtime signals include ratelimited warning/error logs for each command family and JSM tracepoints that expose message type, status, request ID, and result.
- Good validation cases include metric-streamer info/update size checks, D0i3 entry timeout behavior, queue create/destroy in HW scheduling mode, and engine reset error handling.
