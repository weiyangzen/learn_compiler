# Research: sources/linux/drivers/media/platform/rockchip/rkvdec/rkvdec-h264.c

## Purpose

This file is the Rockchip rkvdec H.264 backend. It allocates H.264-specific coherent auxiliary memory, packs SPS/PPS data for hardware, configures decode registers, launches each stateless H.264 decode job, and exports the H.264 `rkvdec_coded_fmt_ops`.

## Important APIs/Data Structures

- `struct rkvdec_h264_priv_tbl` is the coherent hardware table block: CABAC table, scaling list, RPS, 256 SPS/PPS packets, and error-info memory.
- `struct rkvdec_h264_ctx` stores the private table, cached reference lists, and a register shadow.
- `struct rkvdec_sps_pps_packet` and `struct rkvdec_ps_field` support hardware parameter-set bit packing.
- `set_ps_field()` writes arbitrary-width fields into the little packed PPS/SPS word array.
- `assemble_hw_pps()` converts V4L2 H.264 SPS/PPS/decode params into the Rockchip parameter-set packet selected by `pic_parameter_set_id`.
- `set_poc_reg()` maps H.264 top/bottom POC values into the hardware's split POC register layout.
- `config_registers()` fills the register shadow with mode, stream, output, CABAC, reference, POC, PPS, RPS, and error-info addresses.
- `rkvdec_h264_fmt_ops` exports `.adjust_fmt`, `.start`, `.stop`, `.run`, `.try_ctrl`, and `.get_image_fmt`.

## Control Flow

Start flow validates the current SPS, allocates `struct rkvdec_h264_ctx`, allocates the coherent private table, copies the global H.264 CABAC table, and stores the context in `ctx->priv`. Stop flow frees the coherent table and context.

Run flow builds a local `struct rkvdec_h264_run`, calls the common preamble, builds P/B reference lists with V4L2 H.264 helpers, copies scaling matrices, assembles the PPS/SPS packet, resolves reference buffers, assembles the hardware RPS, and configures registers. After `rkvdec_run_postamble()`, it arms the watchdog, primes luma/chroma prefetch caches, and writes the interrupt/config register to start decoding.

Register configuration computes stride-derived Y and YUV sizes, programs input stream DMA and payload length, points hardware at the private CABAC/PPS/RPS/error-info areas, assigns destination and reference frame base addresses, and records current/reference POCs.

## Dependencies

- Uses V4L2 stateless H.264 controls and reflist helpers from `<media/v4l2-h264.h>`.
- Uses videobuf2 DMA-contig helpers through the included mem2mem stack.
- Depends on `rkvdec.h` for device/context/run framework, `rkvdec-regs.h` for register layouts and bit definitions, `rkvdec-cabac.h` for CABAC tables, and `rkvdec-h264-common.h` for shared H.264 helpers and structures.

## Integration Points

- The top-level rkvdec format table consumes `rkvdec_h264_fmt_ops` to bind H.264 coded format handling to this backend.
- The private DMA table is shared between CPU-side assembly and hardware-side reads through programmed base-address registers.
- V4L2 controls provide all stateless codec metadata; source and destination buffers come from the mem2mem queue via the common run preamble.
- Common helpers in `rkvdec-h264-common.c` handle validation, format negotiation, reference lookup, scaling-list copy, and RPS generation.

## Risks

- `set_ps_field()` accepts field/value pairs without range checking; oversized values are masked, which can hide invalid control data if validation is incomplete.
- Hardware addresses are packed into 32-bit PPS fields and some frame base registers are shifted by four bits, so alignment and address-width assumptions matter.
- Reference fallback to the destination buffer prevents null DMA addresses but can mask userspace DPB mistakes until decode quality degrades.
- The parameter-set array is indexed by PPS id; invalid IDs would be dangerous, so correctness depends on V4L2 control validation and array-size assumptions.
- The watchdog is started unconditionally for a run and depends on the wider driver interrupt/completion path to cancel or service it.

## Test/Build Signals

- Build signal: successful compilation checks private-table offsets, register struct usage, and availability of H.264 V4L2 APIs.
- Start-path signal: missing SPS or unsupported SPS should return `-EINVAL`; allocation failures should unwind without leaking the context.
- Runtime signal: successful H.264 decode should show correct output for I/P/B slices, field references, long-term references, and PPS scaling matrices.
- Hardware signal: interrupts should arrive before the 2000 ms watchdog, and cache-prefetch/interrupt register writes should start decoding.
