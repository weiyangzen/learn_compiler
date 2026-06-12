# Research: sources/linux/drivers/media/platform/chips-media/wave5/wave5-hw.c

## Purpose
`wave5-hw.c` is the Wave5 firmware and hardware backend. It programs registers, loads firmware, initializes and resets the VPU, sends firmware commands, queries results, builds decoder and encoder instances, registers framebuffers, drives decode/encode picture commands, and validates encoder open parameters.

## Important APIs/data structures
Key public functions include `wave5_vpu_is_init()`, `wave5_vpu_get_product_id()`, `wave5_vpu_get_version()`, `wave5_vpu_init()`, `wave5_vpu_re_init()`, `wave5_vpu_sleep_wake()`, `wave5_vpu_reset()`, decoder APIs such as `wave5_vpu_build_up_dec_param()`, `wave5_vpu_hw_flush_instance()`, `wave5_vpu_dec_init_seq()`, `wave5_vpu_dec_get_seq_info()`, `wave5_vpu_dec_register_framebuffer()`, `wave5_vpu_decode()`, `wave5_vpu_dec_get_result()`, `wave5_vpu_dec_finish_seq()`, bitstream/display-flag helpers, and encoder APIs such as `wave5_vpu_build_up_enc_param()`, `wave5_vpu_enc_init_seq()`, `wave5_vpu_enc_register_framebuffer()`, `wave5_vpu_encode()`, `wave5_vpu_enc_get_result()`, `wave5_vpu_enc_finish_seq()`, and `wave5_vpu_enc_check_open_param()`.

Important data touched through pointers includes `struct vpu_device`, `struct vpu_instance`, `struct vpu_attr`, `struct dec_info`, `struct enc_info`, `struct dec_initial_info`, `struct dec_output_info`, `struct enc_open_param`, `struct enc_output_info`, `struct frame_buffer`, and `struct vpu_buf`. Internal helpers handle FIO register access, busy polling, command issuing, error printing, feature detection, page remapping, secondary AXI sizing, and encoder crop/stride calculations.

## Control flow
Initialization writes firmware into common DMA memory, clears command registers, remaps firmware pages, programs code/temp buffers and AXI options, configures Wave515 task buffers when needed, starts the VPU, checks command success, then queries firmware/product properties and enables interrupts. Commands flow through `wave5_bit_issue_command()` and `send_firmware_command()`: write instance info and command registers, request a host interrupt, poll busy status, read queue status, and optionally check `W5_RET_SUCCESS`.

Decoder setup allocates a work buffer, writes bitstream buffer addresses and secondary AXI settings, creates a firmware instance, initializes sequence parsing, queries sequence info, registers compressed and linear framebuffers in chunks of up to eight, then issues decode picture commands and queries output info. Encoder setup creates an instance, writes sequence parameters, registers compressed framebuffers and auxiliary buffers, issues encode picture commands, and queries encoded output.

## Dependencies
This file depends on MMIO access through the VDI macros, register definitions in `wave5-regdefine.h`, Wave5 type/constant definitions from `wave5-vpu.h` and `wave5.h`, Linux polling helpers, bitfield helpers, DMA buffer allocation, and firmware command semantics. It assumes register offsets and product codes match the loaded firmware.

## Integration points
Front-end API wrappers and V4L2 decoder/encoder files call this backend through higher-level functions such as open, init sequence, register framebuffers, start one frame, get output info, flush, close, and reset. The VDI layer provides coherent memory and register reads/writes; Kconfig/Makefile link this backend into the `wave5` module.

## Risks
This file is highly hardware-stateful. Risks include busy-poll timeouts, stale firmware command queues, product-specific register differences, DMA buffer leak paths during multi-buffer registration, incorrect secondary AXI sizing, and invalid encoder parameter combinations. Several command registers share offsets by command context, so calling order matters. Some TODOs leave secondary AXI sizing incomplete for Wave521 or encoder cases. Error propagation distinguishes queueing failures, still-running firmware, and timeouts; callers must handle those differences.

## Test/build signals
Build signals include successful linkage against VDI, register, and VPU API symbols. Runtime validation should observe firmware init success, correct product/feature discovery, clean reset/sleep/wake cycles, successful sequence initialization, framebuffer registration, decode/encode interrupts, sane queue counts, and expected output metadata. Negative tests should cover unsupported product IDs, timeout paths, invalid bit depths, insufficient buffers, and rejected encoder parameters.
