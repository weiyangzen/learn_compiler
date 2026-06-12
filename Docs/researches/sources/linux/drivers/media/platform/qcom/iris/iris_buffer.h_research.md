# Research: sources/linux/drivers/media/platform/qcom/iris/iris_buffer.h

## Purpose
`iris_buffer.h` defines the common buffer model used by Iris V4L2, internal-memory, and firmware paths. It provides the buffer type namespace, attribute flags, buffer containers, and public buffer-management APIs implemented in `iris_buffer.c`.

## Important APIs/data structures
`enum iris_buffer_type` identifies user buffers (`BUF_INPUT`, `BUF_OUTPUT`) and many firmware/internal buffers (`BUF_BIN`, `BUF_DPB`, `BUF_PERSIST`, `BUF_COMV`, `BUF_PARTIAL`, and others). `enum iris_buffer_attributes` tracks deferred, pending-release, queued, dequeued, and completed state. `struct iris_buffer` embeds `struct vb2_v4l2_buffer` and stores type, index, fd, sizes, offsets, DMA address, flags, timestamp, and attributes. `struct iris_buffers` is the per-type list/count/size container.

## Control flow
Callers convert vb2 buffers to `iris_buffer` entries, compute required sizes, create internal buffers, queue them to firmware, later release or destroy them, and complete user buffers through `iris_vb2_buffer_done()`. The header itself is declarative but fixes the state vocabulary used throughout command and response handlers.

## Dependencies
It includes `media/videobuf2-v4l2.h`, forward-declares `struct iris_inst`, and is included by HFI common code, instance state, and buffer implementation code.

## Integration points
HFI gen1/gen2 command files translate `enum iris_buffer_type` into firmware buffer types. HFI response files translate firmware buffer completions back into these types and attributes. V4L2 queueing code uses `to_iris_buffer()` to recover the driver wrapper from vb2 buffers.

## Risks
Changing enum values is risky because tables and firmware translators assume stable meanings. Attribute flags are used concurrently by forward queueing and reverse response paths under instance locks, so new states need clear ownership. `struct iris_buffer` layout embeds vb2 first, making `to_iris_buffer()` central to correct casting.

## Test/build signals
Compile errors in many Iris files will catch signature or enum changes. Runtime validation should exercise queue/dequeue, internal buffer release, EOS completion, and dynamic resolution change to cover all attribute transitions.
