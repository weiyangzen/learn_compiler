# Research: sources/linux/drivers/accel/ivpu/vpu_jsm_api.h

## Purpose
`vpu_jsm_api.h` is the shared JSM/IPC ABI between the IVPU driver and firmware. It defines protocol versioning, queue formats, status codes, message types, and the packed payload structures used in every firmware command and response.

## Important APIs/data structures
- Version macros: `VPU_JSM_API_VER_MAJOR`, `VPU_JSM_API_VER_MINOR`, `VPU_JSM_API_VER_PATCH`, `VPU_JSM_API_VER_INDEX`.
- Scheduling and engine constants such as `VPU_HWS_NUM_PRIORITY_BANDS`, `VPU_ENGINE_COMPUTE`, and the job status/error code set.
- IPC channel identifiers: `VPU_IPC_CHAN_ASYNC_CMD`, `VPU_IPC_CHAN_GEN_CMD`, `VPU_IPC_CHAN_JOB_RET`.
- Job-queue layout: `struct vpu_job_queue_entry`, `union vpu_jobq_slot`, `struct vpu_job_queue_header`, `struct vpu_job_queue`.
- Message schema: `enum vpu_ipc_msg_type`, `union vpu_ipc_msg_payload`, and top-level `struct vpu_jsm_msg`.
- Important response/request payloads used elsewhere in this subset include `struct vpu_ipc_msg_payload_engine_reset_done`, `struct vpu_ipc_msg_payload_hws_create_cmdq`, `struct vpu_ipc_msg_payload_hws_set_context_sched_properties`, and `struct vpu_jsm_metric_streamer_done`.

## Control flow
- The header encodes multiple driver control planes:
  job submission through firmware-visible queues,
  asynchronous command/response IPC through `struct vpu_jsm_msg`,
  hardware scheduling configuration,
  metric-streaming control,
  trace configuration,
  and power-management messages like D0i3 and DCT.
- Driver code fills the relevant payload member based on `.type`, sends the message on the documented channel, and expects the matching response payload layout.

## Dependencies
- Protocol-only header with packed structures; its consumers live on both firmware and kernel sides.
- The queue and message layout is referenced directly by `ivpu_job.c`, `ivpu_jsm_msg.c`, `ivpu_trace.h`, and metric-streaming logic.

## Integration points
- `ivpu_job.c` writes `struct vpu_job_queue` entries into command queue memory and handles `JOB_DONE` payloads.
- `ivpu_jsm_msg.c` is effectively a typed wrapper layer around this entire schema.
- Tracepoints stringify and expose message type, status, request ID, and result fields from `struct vpu_jsm_msg`.
- PM and metric-streaming code use dedicated payload types defined here for heartbeat, state dump, D0i3, DCT, and metrics.

## Risks
- This header is the most protocol-dense part of the subset. Any packing or field drift would silently corrupt host/firmware communication.
- Multiple status codes map to policy decisions in host code, especially engine-reset-required ranges and preemption-related values.
- Because payloads share a union, callers must keep type/payload pairing exact; the compiler cannot validate semantic mismatches.

## Test/build signals
- Build signal: widespread inclusion means ABI drift usually surfaces as compile errors or struct-field breakage across many files.
- Runtime validation should cover queue submission/completion, JSM command/response decoding, metric-streamer data sizes, hardware scheduling setup, and power-control messaging.
