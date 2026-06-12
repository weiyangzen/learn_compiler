# Research: sources/linux/drivers/media/platform/qcom/iris/iris_vb2.c

## Purpose
This file implements videobuf2 queue operations for Iris decoder and encoder sessions. It validates session limits, opens firmware sessions, starts and stops streaming, prepares buffers, queues user buffers, and handles immediate EOS/last-buffer completion during drain or dynamic resolution change.

## Important APIs/data structures
Exported vb2 callbacks are `iris_vb2_buf_init()`, `iris_vb2_queue_setup()`, `iris_vb2_start_streaming()`, `iris_vb2_stop_streaming()`, `iris_vb2_buf_prepare()`, `iris_vb2_buf_out_validate()`, and `iris_vb2_buf_queue()`. Internal checks validate per-instance MBPF, resolution bounds, core MBPF, and whether the instance is present in the core session list.

## Control flow
Queue setup validates requested planes and sizes, opens the HFI session once per session, and transitions to `IRIS_INST_INIT`. Stream-on scales power, validates support, dispatches to decoder or encoder input/output stream-on handlers, and queues deferred/internal buffers once both planes are streaming. On errors it marks queued buffers and the instance error. Buffer queueing converts vb2 buffers to driver buffers, defers when queues are not streaming, or sends them to codec-specific qbuf paths.

## Dependencies
It depends on vb2 DMA-contig, V4L2 events/mem2mem, Iris state, instance, buffer, power, decoder, and encoder modules.

## Integration points
`iris_vidc.c` installs these callbacks in `iris_vb2_ops`. Codec files perform the domain-specific stream-on and qbuf work. HFI/internal-buffer code handles actual firmware submission.

## Risks
A stream-on failure moves the instance to error. `iris_scale_power()` is called but not checked in `start_streaming()`. Empty output-plane buffers are rejected before firmware submission, while capture buffers can be consumed to synthesize LAST/EOS.

## Test/build signals
Runtime tests should cover `REQBUFS`, `STREAMON` in both plane orders, deferred qbufs, drain EOS, DRC last-buffer handling, buffer-size validation, session-limit rejection, and clean `STREAMOFF`.
