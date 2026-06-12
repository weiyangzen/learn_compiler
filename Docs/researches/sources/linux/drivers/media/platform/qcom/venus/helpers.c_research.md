# Research: sources/linux/drivers/media/platform/qcom/venus/helpers.c

## Purpose
`helpers.c` bridges V4L2/vb2 mem2mem queue behavior to HFI sessions. It manages codec/format validation, buffer requirements, internal and DPB buffer allocation, frame-size arithmetic, property programming, timestamp metadata, queue callbacks, and session start/stop orchestration.

## Important APIs/Data Structures
Public helpers include codec/format checks, `venus_helper_get_bufreq()`, frame-size functions, HFI property setters, DPB/internal buffer alloc/free/realloc/queue functions, vb2 callbacks, mem2mem callbacks, and `venus_helper_session_init()`. Internal `struct intbuf` tracks firmware-owned internal/DPB DMA buffers and ownership.

## Control Flow
Streaming start allocates internal buffers, registers static capture buffers when required, scales PM load, loads HFI resources, and starts the session. Buffer queueing inserts vb2 buffers into mem2mem queues, caches payload, optionally delays read-only capture buffers, converts vb2 metadata into `hfi_frame_data`, and calls `hfi_session_process_buf()`. Streaming stop stops/unloads/deinitializes HFI, unregisters/free buffers, aborts on error, returns queued buffers, and releases PM/core ownership.

## Dependencies
The file depends on vb2 DMA-contig, V4L2 mem2mem, HFI protocol constants, HFI session APIs, platform capability/buffer calculations, PM scaling, and parser-populated platform caps.

## Integration Points
Decoder and encoder frontends use these helpers for queue ops, controls, format negotiation, and session setup. HFI messages call back into buffer completion paths through instance ops that consume the helper-managed queues.

## Risks
Buffer ownership is subtle, especially DPB buffers, read-only references, dynamic versus static buffer modes, and delayed work. Incorrect size or format calculation can underallocate buffers. Error paths mix HFI abort, vb2 error completion, PM release, and list reinitialization.

## Test/Build Signals
Build signals include V4L2/vb2/HFI symbol availability. Runtime validation requires encode/decode streaming, dynamic resolution change, 10-bit/UBWC formats, DPB allocation/free, stop-streaming under error, suspend/resume, and mem2mem job abort paths.
