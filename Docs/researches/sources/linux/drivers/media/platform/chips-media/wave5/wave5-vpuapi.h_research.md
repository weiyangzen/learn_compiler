# Research: sources/linux/drivers/media/platform/chips-media/wave5/wave5-vpuapi.h

## Purpose
This header defines the shared Wave5 API contract: codec standards, firmware commands, frame formats, interrupt bits, open/sequence/frame/result structures, device and instance state, and public function prototypes for VDI and VPU operations.

## Important APIs/Data Structures
Key enums include `product_id`, `vpu_instance_type`, `vpu_instance_state`, `cod_std`, `wave_std`, `codec_command`, `frame_buffer_format`, `wave5_interrupt_bit`, `pic_type`, `sw_reset_mode`, and `tiled_map_type`. Key structures include `vpu_attr`, `frame_buffer`, `vpu_rect`, `dec_open_param`, `dec_initial_info`, `dec_output_info`, `queue_status_info`, `enc_wave_param`, `enc_open_param`, `enc_initial_info`, `enc_param`, `enc_output_info`, `dec_info`, `enc_info`, `vpu_device`, `vpu_instance_ops`, and `vpu_instance`. It also declares all `wave5_vpu_dec_*`, `wave5_vpu_enc_*`, and `wave5_vdi_*` functions used by the front ends.

## Control Flow
The header does not execute logic, but its state enums define the lifecycle enforced by the encoder/decoder code: none, open, sequence initialization, picture run, and stop. Its command enums define side-channel operations such as rotation, mirroring, queue-status queries, display-flag reset, and sequence info retrieval.

## Dependencies
It includes Linux `kfifo`, `idr`, `genalloc`, V4L2 device/mem2mem/ctrl headers, Wave5 error/config headers, and VDI declarations. The declared structures embed V4L2 objects and Linux synchronization primitives, so users must include this header in kernel media-driver contexts.

## Integration Points
All listed Wave5 C files depend on this header for shared state layout. `wave5-vpu-enc.c` consumes encoder structures and instance/device fields directly. `wave5-vpu.c` uses `vpu_device`, `vpu_instance`, interrupt bits, and product IDs. `wave5-vpuapi.c` implements the prototypes and mutates `enc_info`/`dec_info`.

## Risks
Because `struct vpu_instance` mixes encoder and decoder fields, queue state, DMA buffers, V4L2 controls, and firmware state, layout changes have broad impact. Constants such as `WAVE5_MAX_FBS`, `MAX_REG_FRAME`, and `pts_map[32]` define hard limits that front ends must respect. Bitfield-heavy encoder parameters must match firmware expectations exactly.

## Test/Build Signals
Compile success across the Wave5 driver validates most of the header contract. Runtime validation comes from successful control-to-parameter mapping, correct interrupt reason decoding, and firmware accepting open/sequence/frame structures without parameter errors.
