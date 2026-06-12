# Research: sources/linux/drivers/media/platform/rockchip/rkvdec/rkvdec-hevc.c

## Purpose

This file is the Rockchip rkvdec HEVC backend. It allocates HEVC-specific coherent auxiliary memory, packs SPS/PPS and per-slice RPS records for hardware, configures decode registers, launches HEVC decode jobs, validates SPS controls, and exports the HEVC `rkvdec_coded_fmt_ops`.

## Important APIs/Data Structures

- `struct rkvdec_hevc_priv_tbl` is the coherent hardware table block: CABAC table, scaling list, PPS/SPS packet array, and per-slice RPS packets.
- `struct rkvdec_hevc_ctx` stores the private table, scaling-matrix cache, and register shadow.
- `struct rkvdec_sps_pps_packet`, `struct rkvdec_rps_packet`, and `struct rkvdec_ps_field` support packed hardware table writes.
- `set_ps_field()` writes bitfields into hardware packet word arrays.
- `assemble_hw_pps()` converts HEVC SPS/PPS controls into a hardware parameter-set packet and writes the scaling-list DMA address.
- `assemble_sw_rps()` creates the per-slice RPS packet table used by hardware for L0/L1 references, low-delay indication, RPS bit offsets, and reference counts.
- `config_registers()` programs decode mode, strides, stream/output/reference addresses, CABAC/PPS/RPS base addresses, slice count, and current/reference POCs.
- `rkvdec_hevc_fmt_ops` exports backend operations for the top-level decoder.

## Control Flow

Start flow allocates `struct rkvdec_hevc_ctx`, allocates its coherent private table, copies the global HEVC CABAC table, and stores the context in `ctx->priv`. Stop flow frees both allocations.

Run flow calls `rkvdec_hevc_run_preamble()`, assembles or reuses the scaling-list table, assembles the hardware PPS/SPS packet, assembles software RPS packets for each slice, and configures registers. It then performs the common postamble, arms the watchdog, primes prefetch caches, applies a QoS-disabling quirk when required by the variant, and writes the interrupt/config register to start decoding. The final start bit includes `RKVDEC_WR_DDR_ALIGN_EN` only when tiles are not enabled.

Validation flow is handled by `rkvdec_hevc_validate_sps()` through try-control. It rejects chroma formats above 4:2:0, mismatched luma/chroma depth, bit depths other than 8 or 10 bit, and dimensions larger than the coded format.

## Dependencies

- Uses V4L2 HEVC stateless controls and mem2mem/videobuf2 buffer APIs.
- Depends on `rkvdec.h` for device/context framework and quirks, `rkvdec-regs.h` for hardware register layout and interrupt bits, `rkvdec-cabac.h` for the HEVC CABAC table, and `rkvdec-hevc-common.h` for run state and shared helpers.
- Uses `get_ref_buf()` from the HEVC common file to translate DPB entries into DMA-capable buffers.

## Integration Points

- The top-level rkvdec coded-format table consumes `rkvdec_hevc_fmt_ops`.
- The coherent private table is shared between CPU packing routines and hardware reads via `cabactbl_base`, `pps_base`, and `rps_base`.
- PPS packing integrates tile metadata, scaling-list address, transform/PCM/deblocking flags, and bit-depth/chroma information from stateless controls.
- Register programming integrates source bitstream buffers, destination capture buffers, DPB reference buffers, and the first slice's current POC.
- Variant quirks and matrix-flattening operations affect runtime behavior through `ctx->dev->variant`.

## Risks

- `assemble_sw_rps()` indexes `priv_tbl->rps[j]` for `run->num_slices`; correctness depends on slice count not exceeding `RKV_RPS_LEN`.
- Per-reference bit packing for L0/L1 has non-linear offsets and padding, making off-by-one errors hard to detect without hardware tests.
- `rkvdec_hevc_validate_sps()` is only wired into try-control in this file; start does not repeat the explicit SPS validation shown in the H.264 backend.
- HEVC stream length is programmed as `round_up(payload, 16) + 64`, so buffer padding assumptions are part of the hardware contract.
- Reference register setup covers 15 entries and derives field/usage flags from a generated bitmask based on active DPB count; unusual DPB layouts need runtime validation.

## Test/Build Signals

- Build signal: successful compilation validates private-table layout, HEVC control field names, register definitions, and CABAC table sizing.
- Try-control signal: unsupported SPS chroma, bit depth, or oversized dimensions should return `-EINVAL`.
- Runtime signal: HEVC streams with multiple slices, B slices, long-term references, tiles on/off, scaling matrices, and 10-bit content should decode correctly.
- Hardware signal: decode completion should arrive before the 2000 ms watchdog; variants with `RKVDEC_QUIRK_DISABLE_QOS` should exercise the quirk path before start.
