# Research: sources/linux/drivers/media/platform/st/sti/hva/hva-v4l2.c

## Purpose
This file implements the V4L2 memory-to-memory user interface and platform-driver lifecycle for the ST HVA video encoder. It exposes an encoder video node, validates OUTPUT frame formats and CAPTURE stream formats, manages H.264 controls, queues videobuf2 DMA-contiguous buffers, schedules encode work, and binds the logical V4L2 instance to the hardware/codec layer.

## Important APIs and Data Structures
- `hva_ioctl_ops` exposes querycap, enum/g/try/s format, stream parameters, buffer operations, and control event subscription for a mem2mem encoder.
- `hva_ctrls_setup()` creates MPEG/H.264 V4L2 controls and writes updates into `struct hva_controls` through `hva_s_ctrl()`.
- `hva_m2m_ops` supplies `device_run`, `job_abort`, and `job_ready` to V4L2 mem2mem scheduling.
- `hva_qops` supplies vb2 queue setup, buffer preparation, queueing, and stream start/stop callbacks.
- `hva_encoders[]` is the local registry of compiled encoder backends, currently `nv12h264enc` and `nv21h264enc` declared in `hva.h`.
- Format helpers compute frame size, stride, alignment, and estimated compressed stream size for NV12/NV21 to H.264.

## Control Flow
Probe allocates `struct hva_dev`, coerces 32-bit DMA, calls hardware probe, registers encoder backends and their formats, registers a `v4l2_device`, creates debugfs if enabled, creates an encode workqueue, and registers a mem2mem `video_device`. Opening a file allocates `struct hva_ctx`, initializes V4L2 file handle, controls, queues, mutexes, default frame/stream parameters, and debug state. Userspace sets OUTPUT and CAPTURE formats; `TRY_FMT` clamps dimensions and validates encoder compatibility, while `S_FMT` stores resolved frame/stream state unless the target queue is streaming.

When both queues start streaming, `hva_start_streaming()` reserves an instance slot and opens the selected encoder. A mem2mem run queues `hva_run_work()` on the driver workqueue; the worker removes one source frame and one destination stream buffer, calls `enc->encode(ctx, frame, stream)`, copies timestamps/sequence metadata, sets payload size from `stream->bytesused`, completes buffers, and finishes the mem2mem job. Stop streaming drains queued buffers, closes the encoder only after both queues have stopped, clears the instance slot, and resets abort state.

## Dependencies
This file depends on V4L2 core, V4L2 mem2mem, V4L2 controls/events/ioctls, videobuf2 DMA-contig memory, platform-driver APIs, and the local `hva.h` and `hva-hw.h` interfaces. Runtime PM hooks delegate to `hva_hw_runtime_suspend()` and `hva_hw_runtime_resume()`. Actual bitstream generation is delegated through `struct hva_enc` operations.

## Integration Points
The file is the V4L2-facing integration point for HVA hardware. It registers a `/dev/video*` mem2mem node named from `HVA_NAME` plus hardware version, stores the driver object as video drvdata, and uses `hva_hw_probe()`/`hva_hw_remove()` for register/IRQ/clock setup. It also integrates optional HVA debugfs through context/device callbacks and exposes Open Firmware matching for `st,st-hva`.

## Risks
The stream buffer size is only an estimate unless userspace supplies a larger `sizeimage`, so encoder output larger than expected can propagate as encode or buffer errors. Instance accounting relies on start/stop pairing across two queues; release contains a defensive close path, but mismatched streaming teardown can still affect `nb_of_instances`. Capture `QBUF` accepts prefilled `bytesused` for headers and copies it into `hva_stream`, so invalid userspace header sizes can influence encoder behavior. Format compatibility is driven by registered encoder pairs; adding encoders without updating size/stride/alignment helpers can create silent mismatches.

## Test and Build Signals
Build inclusion comes from the HVA driver's Kconfig/Makefile outside this work item, plus local references to `CONFIG_VIDEO_STI_HVA_DEBUGFS`. Compile signals include successful resolution of V4L2 mem2mem/vb2 APIs and local hardware/encoder symbols. Runtime validation signals are video node registration logs, successful format negotiation for NV12/NV21 to H.264, streaming with paired OUTPUT/CAPTURE buffers, interrupt/hardware completion from the encoder backend, and clean stop/release summaries without system, encode, or frame errors.
