# Research: sources/linux/drivers/media/platform/st/sti/delta/delta-v4l2.c

## Purpose
This file is the DELTA V4L2 memory-to-memory decoder frontend and platform driver. It registers the video device, negotiates compressed input and decoded output formats, manages access-unit/frame vb2 queues, schedules decoder work, handles EOS commands/events, and controls runtime PM.

## Important APIs/data structures
Important tables and ops include `delta_decoders`, stream/frame format registration arrays, `v4l2_ioctl_ops`, `v4l2_m2m_ops`, source and destination `vb2_ops`, `v4l2_file_operations`, `dev_pm_ops`, and platform OF match data. It manipulates `struct delta_ctx`, `delta_au`, `delta_frame`, `delta_streaminfo`, `delta_frameinfo`, DTS FIFO entries, and frame lifecycle bits.

## Control flow
Open initializes a context with defaults, a mem2mem context, DTS list, work item, and state `WF_FORMAT`. Format ioctls choose a decoder and negotiate stream/frame constraints. Starting the output queue opens a decoder if needed, decodes the first header AU, obtains streaminfo/frameinfo, and transitions toward ready state. Mem2mem scheduling queues `delta_run_work`, which removes one AU, powers hardware if the decoder does not manage PM, calls decoder `decode`, pushes DTS, drains available frames through `get_frame`, completes buffers, requeues free frames, and finishes the m2m job. Destination queue setup/preparation maps frame DMA addresses and calls decoder setup. Decoder stop commands drain/complete EOS and send events.

## Dependencies
The file depends on V4L2 core, v4l2-mem2mem, videobuf2 DMA-contig, platform devices, clocks, runtime PM, workqueues, rpmsg IPC initialization, and decoder backends declared through `delta.h`.

## Integration points
It is the central integration point for `delta-mem.c`, `delta-ipc.c`, `delta-debug.c`, and `delta-mjpeg-dec.c`. It exposes the `st-delta` platform module to userspace and bridges vb2 buffers to decoder ops.

## Risks
State transitions around header parsing, streamon, drain/EOS, abort, and queue stop are complex. Frame state bits must stay synchronized with mem2mem ownership and decoder recycling to prevent starvation or double completion. Runtime PM must be balanced on decode errors. DTS FIFO length must match output-frame production behavior, especially interlaced `-ENODATA` cases.

## Test/build signals
Build signal is the `st-delta` module linking with at least one decoder. Runtime signals include video node registration, supported MJPEG/NV12 enumeration, successful header parsing on first AU, decoded frame dequeue, EOS event delivery, clean streamoff/release, and autosuspend/resume without leaked PM references.
