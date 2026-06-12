# Research: sources/linux/drivers/media/platform/st/sti/hva/hva-h264.c

## Purpose
This file implements H.264 encoding support for HVA. It prepares firmware/hardware task descriptors, manages H.264-specific scratch buffers, emits SPS/PPS/SEI/filler data where needed, validates level/rate constraints, and exposes NV12/NV21-to-H.264 encoder descriptors.

## Important APIs/data structures
Important data includes the H.264 level table `h264_infos_list`, enums for bitrate control, entropy mode, picture type, sampling mode, NALU type, and SEI payloads, plus task/control structures used to program the hardware command. Key functions include slice/data/SEI NAL filling, `hva_h264_prepare_task`, stream-size/stuffing helpers, `hva_h264_open`, `hva_h264_close`, `hva_h264_encode`, and exported `nv12h264enc`/`nv21h264enc`.

## Control flow
Opening allocates encoder-private buffers sized from frame dimensions and codec constraints. For each frame, `hva_h264_encode` prepares a task from context controls and frame/stream buffer addresses, calls the hardware execution API with `H264_ENC`, computes output payload including hardware-produced stream data and any stuffing, and updates reference/reconstruction state. Close releases the private buffers.

## Dependencies
The file depends on `hva.h` for encoder context, controls, frames, streams, and encoder descriptors, and on `hva-hw.h` for command execution. It uses V4L2 H.264 control enums and kernel bit/byte helpers.

## Integration points
The HVA V4L2 frontend advertises the exported encoder descriptors and calls their open/encode/close methods. `hva-hw.c` executes the prepared command in hardware, and `hva-mem.c` supplies private DMA buffers.

## Risks
H.264 level/rate/CPB math and buffer sizing are sensitive to frame dimensions and user controls. Incorrect task fields can produce invalid bitstreams or hardware errors. Stream-size accounting must reserve enough room for headers, filler, and firmware output without overrunning the vb2 stream buffer.

## Test/build signals
Build signal is inclusion in `st-hva`. Runtime validation should cover NV12 and NV21 input, SPS/PPS presence, bitrate modes, entropy modes, GOP/frame numbering, output payload sizes, and successful `hva_hw_execute_task` completion without HVA hardware errors.
