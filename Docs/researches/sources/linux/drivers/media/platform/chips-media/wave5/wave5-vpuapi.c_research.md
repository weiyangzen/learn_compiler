# Research: sources/linux/drivers/media/platform/chips-media/wave5/wave5-vpuapi.c

## Purpose
This file implements the mid-level Wave5 VPU API used by V4L2 encoder/decoder front ends. It validates open/frame parameters, serializes hardware access under `hw_lock`, manages codec-instance bookkeeping, wraps low-level firmware commands, and frees per-instance DMA buffers on close/reset paths.

## Important APIs/Data Structures
The public APIs include `wave5_vpu_init_with_bitcode()`, `wave5_vpu_flush_instance()`, `wave5_vpu_get_version_info()`, the `wave5_vpu_dec_*` family, and the `wave5_vpu_enc_*` family. Important structures are `struct vpu_instance`, `struct vpu_device`, `struct dec_info`, `struct enc_info`, `struct dec_open_param`, `struct enc_open_param`, `struct dec_output_info`, `struct enc_output_info`, `struct frame_buffer`, and `struct queue_status_info`.

## Control Flow
Initialization checks firmware bitcode and calls `wave5_initialize_vpu()`, which resets and initializes the VPU unless it is already active. Decode open validates bitstream buffer alignment/size, initializes stream pointers, and builds firmware parameters. Decode sequence init, framebuffer registration, bitstream update, picture decode, display-flag control, and output-info retrieval each wrap a lower-level Wave5 command with `hw_lock`. Encode open validates `enc_open_param`, stores it in `enc_info`, and calls the low-level encoder parameter builder. Encode sequence init records `enc_initial_info`; framebuffer registration fills compressed frame-buffer metadata; `wave5_vpu_enc_start_one_frame()` validates stream buffer alignment, maps PTS by source index, and calls `wave5_vpu_encode()`; `wave5_vpu_enc_get_output_info()` retrieves firmware results and restores PTS. Close paths repeatedly try finish-sequence commands, tolerate `WAVE5_SYSERR_VPU_STILL_RUNNING` up to `MAX_FIRMWARE_CALL_RETRY`, and release DMA buffers.

## Dependencies
The file includes runtime PM, delay, bug handling, `wave5-vpuapi.h`, `wave5-regdefine.h`, and `wave5.h`. It delegates actual register/firmware operations to functions declared in `wave5.h` and memory management to VDI helpers declared in `wave5-vpuapi.h`.

## Integration Points
`wave5-vpu.c` uses initialization and version APIs during firmware load. Encoder and decoder front ends call the open/close/sequence/framebuffer/start/result APIs during V4L2 streaming. `wave5_vpu_flush_instance()` integrates with decoder display-flag handling to unblock firmware flushes.

## Risks
The API assumes callers have prepared coherent instance state before invoking low-level commands. Several paths release `hw_lock` temporarily to fetch decoder output or set display flags, so races are possible if instance lifecycle is not controlled by the V4L2 layer. Encode PTS storage uses `pts_map[32]`, relying on source indices staying within firmware-supported frame-buffer count. Some close error paths call runtime PM helpers in unusual sequences, which should be audited with suspend/resume testing.

## Test/Build Signals
Build signals are successful linkage with low-level Wave5 functions and VDI memory helpers. Runtime signals include firmware initialization/version success, valid sequence initialization, successful frame-buffer registration, encode/decode frame completion, no alignment validation failures for valid buffers, and clean close without timeout or leaked DMA buffers.
