# Research: sources/linux/drivers/media/platform/chips-media/wave5/wave5-vpu-enc.c

## Purpose
This file is the V4L2 mem2mem encoder front end for the Chips&Media Wave5 VPU. It exposes a `/dev/video*` encoder node, advertises H.264 and HEVC capture formats with raw YUV output-queue inputs, maps V4L2 controls into Wave5 encoder parameters, and drives the encode sequence through the shared Wave5 VPU API.

## Important APIs/Data Structures
The driver centers on `struct vpu_instance`, `struct vpu_format`, `struct enc_open_param`, `struct enc_param`, `struct enc_output_info`, `struct frame_buffer`, and V4L2/vb2 mem2mem queue objects. `enc_frmsize` and `enc_fmt_list` define the supported coded and raw formats. The public registration API is `wave5_vpu_enc_register_device()`/`wave5_vpu_enc_unregister_device()`. Internal entry points include `start_encode()`, `wave5_vpu_enc_finish_encode()`, `wave5_set_enc_openparam()`, `initialize_sequence()`, `prepare_fb()`, `wave5_vpu_enc_device_run()`, and `wave5_vpu_open_enc()`.

## Control Flow
Open allocates a `vpu_instance`, creates a mem2mem context, installs encoder controls, sets default formats, allocates an instance ID, and links the instance into the device list. `S_FMT` on output configures raw input details such as plane layout, chroma interleave, NV21 order, colorspace, and conformance window; `S_FMT` on capture selects H.264 or HEVC. Streaming output opens the firmware instance with `wave5_vpu_enc_open()`, applies rotation/mirror commands, initializes the sequence once both queues are ready, registers compressed reconstruction frame buffers, and transitions to `PIC_RUN`. `device_run` calls `start_encode()`, which takes the next source and destination buffers, builds DMA-backed `frame_buffer` and `enc_param` values, submits `wave5_vpu_enc_start_one_frame()`, and removes the source buffer from the ready queue until firmware reports completion. Interrupt completion calls `wave5_vpu_enc_finish_encode()`, which retrieves `enc_output_info`, completes source and destination buffers, marks key/P/B frames, handles EOS, and finishes the mem2mem job.

## Dependencies
This file includes `wave5-helper.h` and uses definitions from `wave5-vpu.h`, `wave5-vpuapi.h`, and `wave5-vpuconfig.h` through that include chain. It depends heavily on V4L2 mem2mem, vb2 DMA-contig queues, runtime PM, V4L2 controls, and Wave5 API functions implemented in `wave5-vpuapi.c`. Hardware command execution is abstracted behind lower-level Wave5 functions declared in `wave5.h`.

## Integration Points
`wave5-vpu.c` calls `wave5_vpu_enc_register_device()` during platform probe when match data advertises encoder capability. Per-instance completion is wired through `struct vpu_instance_ops.finish_process`, so the common IRQ code can invoke `wave5_vpu_enc_finish_encode()`. The file also shares `wave5_vpu_queue_init()`, `wave5_return_bufs()`, format helpers, cleanup helpers, and release helpers with the decoder side via the helper layer.

## Risks
State transitions are strict but not fully protected by the declared `state_spinlock`; misuse during streamon/streamoff paths could trigger warnings. `start_encode()` relies on correct plane sizes and format metadata to derive chroma addresses for single-, two-, and three-plane inputs. `wave5_vpu_enc_finish_encode()` fetches source buffers directly from vb2 by firmware-reported index, so invalid or stale indices are risky. `wave5_vpu_enc_stop_streaming()` drains firmware report queues by polling command status and can exit on timeout with queued work only partially flushed. There are also subtle control mappings, such as H/V flip bit composition and HEVC intra-period handling, that affect firmware behavior.

## Test/Build Signals
Build coverage comes from compiling the Wave5 media driver with the encoder enabled through the platform driver. Runtime signals include V4L2 format enumeration, control setup success, streamon sequence initialization, successful frame completion with nonzero capture payloads, EOS event delivery after `V4L2_ENC_CMD_STOP`, and absence of `wave5_vpu_wait_interrupt()` timeouts or `WAVE5_SYSERR_QUEUEING_FAIL` errors.
