# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxtu102.c

## Purpose

This file defines the TU102/Turing graphics-context generation hooks for Nouveau's `gf100_grctx` framework. It mostly reuses generic Pascal/Volta-era helpers while overriding a few TU102-specific register writes, SM-id programming, software-bundle initialization, and an "unknown" context buffer patch area.

## Important APIs/data structures

- `tu102_grctx` is the exported `const struct gf100_grctx_func` function table for TU102.
- `tu102_grctx_generate_r419c0c(struct gf100_gr *gr)` writes masks to registers `0x419c0c`, `0x40584c`, and `0x400080`.
- `tu102_grctx_generate_sm_id(struct gf100_gr *gr, int gpc, int tpc, int sm)` maps the logical TPC through `gv100_gr_nonpes_aware_tpc()` and writes the SM id into two TPC-local registers.
- `tu102_grctx_init_unknown_bundle_init_0[]` is a short `struct gf100_gr_init` sequence, wrapped by `tu102_grctx_pack_sw_bundle64_init[]` as a type-64 software bundle pack.
- `tu102_grctx_generate_unknown(struct gf100_gr_chan *chan, u64 addr, u32 size)` patches four context-image registers with an address/size pair and a zero.

## Control flow

There is no full generator loop in this file. Control enters through the `tu102_grctx` function table owned by the common `gf100_grctx` infrastructure. Most slots point to shared helpers such as `gf100_grctx_generate_main`, `gv100_grctx_generate_unkn`, `gm107_grctx_generate_bundle`, `gp100_grctx_generate_pagepool`, `gv100_grctx_generate_attrib_cb`, `gv100_grctx_generate_attrib`, `gv100_grctx_generate_rop_mapping`, and `gm200_grctx_generate_r406500`.

TU102-specific flow happens when the common generator invokes the table slots: bundle64 init consumes the local init pack; the unknown-buffer hook patches the channel context; SM-id generation uses Volta non-PES-aware TPC mapping before writing `TPC_UNIT(gpc, tpc, ...)`; and `r419c0c` applies the TU102 register masks.

## Dependencies

The file includes `ctxgf100.h`, which supplies the GF100 context framework types, register macros, and helper declarations. It depends on `nvkm_mask`, `nvkm_wr32`, `gf100_grctx_patch_wr32`, `TPC_UNIT`, `struct gf100_gr`, `struct gf100_gr_chan`, and many shared context generator functions named in `tu102_grctx`.

## Integration points

`tu102_grctx` is the integration surface. A TU102 graphics-engine descriptor can reference this table to use common GF100-style context construction with TU102 sizes and overrides. Size fields such as `bundle_size`, `pagepool_size`, `attrib_nr(_max)`, `unknown_size`, `alpha_nr(_max)`, and `gfxp_nr` define memory layout expectations for channel contexts.

## Risks

The `unknown` hook contains a `/*XXX: guess */` comment on the size shift, so that field is explicitly uncertain. Address and size values are shifted by eight bits before patching; wrong alignment or size accounting can break context-buffer access. The SM-id hook depends on `gv100_gr_nonpes_aware_tpc()` returning the physical TPC index expected by TU102 registers. Function-table size constants must match hardware and shared helper assumptions.

## Test/build signals

Build validation requires compiling the Nouveau driver with TU102/Turing support. Runtime signals include successful GR initialization, channel creation, context switches, correct SM/TPC enumeration, and no faults around the unknown context buffer. I did not run a kernel build for this research pass.
