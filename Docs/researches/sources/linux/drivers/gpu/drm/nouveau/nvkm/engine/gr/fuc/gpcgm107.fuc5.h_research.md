# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/gpcgm107.fuc5.h

## Purpose

This header embeds the GM107 GPC fuc5 firmware image. It is the GPC-side microcode used by Nouveau for Maxwell GM107-class graphics context initialization, per-TPC strand handling, MMIO context transfer, interrupt handling, and hub/GPC coordination.

## Important APIs/data structures

- `gm107_grgpc_data[]` is the data image with GPC/TPC/unknown MMIO-list offsets, topology fields, and `cmd_queue`.
- `gm107_grgpc_code[]` is the fuc5 instruction image.
- Labelled routines include queue helpers, MMIO read/write/wait helpers, `mmctx_size`, `mmctx_xfer`, `mmctx_exec_loop`, `mmctx_stop`, strand helpers, `strand_ctx_init`, `ctx_init_strand_loop`, `tpc_strand_wait`, `tpc_strand_busy`, `init`, `init_unk_loop`, `tpc_strand_init_tpc_loop`, `tpc_strand_init_idx_loop`, `main`, `ih`, `hub_barrier_done`, `ctx_redswitch`, and context-transfer routines.

## Control flow

The first part of the image defines reusable queue/MMIO/wait and MMIO-context routines. GM107 then adds explicit TPC strand wait/busy handling and deeper TPC strand initialization loops. The `init` path initializes unknown units and TPC strand indices. The `main` loop waits for work, handles interrupts and hub barrier completion, performs red-switch delay, and executes context transfer with load/non-load branches and post-transfer cleanup.

## Dependencies

The C dependency is only that `uint32_t` is available in the including unit. Runtime dependencies are fuc5 falcon execution, GM107 graphics MMIO semantics, populated data fields, and a hub firmware image that speaks the same queue/barrier protocol.

## Integration points

The `gm107_` symbols are the chip-specific selection points. The data layout is consumed directly by firmware, and the added TPC-strand labels indicate integration with GM107's per-TPC context scheduling behavior. This GPC image should be paired with the matching hub image chosen by the surrounding GR firmware setup.

## Risks

GM107 differs materially from GK208 despite both using fuc5 encoding: it has extra TPC strand wait/busy and initialization code and a longer instruction array. Treating fuc5 images as interchangeable would risk context-switch deadlocks or incomplete TPC initialization. Word-level edits require hardware validation.

## Test/build signals

Build validation is successful compilation wherever the header is included. Runtime validation is successful GM107 firmware load, TPC strand initialization, hub barrier completion, and stable channel context save/load under graphics workloads. I did not run a kernel build for this research pass.
