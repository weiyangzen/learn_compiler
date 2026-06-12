# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/gpcgf117.fuc3.h

## Purpose

This header embeds the GF117 GPC falcon microcode image as static C arrays. It is a GPC-side firmware variant for graphics context initialization and transfer, derived from the same fuc3-era structure as nearby GF100/GK104/GK110 variants but with the GF117 symbol prefix and data-layout offsets.

## Important APIs/data structures

- `gf117_grgpc_data[]` is the firmware data segment. It includes `gpc_mmio_list_head/tail`, `tpc_mmio_list_head/tail`, `unk_mmio_list_head/tail`, `gpc_id`, `tpc_count`, `tpc_mask`, `unk_count`, `unk_mask`, and `cmd_queue`.
- `gf117_grgpc_code[]` is the firmware instruction segment.
- Labelled code routines include queue put/get helpers, MMIO read/write/wait helpers, `mmctx_size`, `mmctx_xfer`, `mmctx_stop`, `strand_wait`, `strand_pre`, `strand_post`, `strand_set`, `strand_ctx_init`, `ctx_init_strand_loop`, `init`, `init_unk_loop`, `wait`, `main`, `ih`, `hub_barrier_done`, `ctx_redswitch`, and `ctx_xfer`.

## Control flow

Execution is organized around helper routines first, then initialization, then a persistent wait/main loop. Initialization sets up per-GPC and per-TPC/unknown-unit context state, including the labelled `init_unk_loop`. During normal operation, the firmware waits for queue or interrupt events, handles hub barrier completion, runs red-switch delay logic, and performs context transfers through `ctx_xfer`, `ctx_xfer_not_load`, `ctx_xfer_post`, and `ctx_xfer_done`.

## Dependencies

The header assumes `uint32_t` is available from the including source. It has no preprocessor guard and no include dependencies of its own. Runtime dependencies are the GPC falcon ISA, the GF117 graphics register map, matching hub firmware, and host code that fills the data segment fields before execution.

## Integration points

The static arrays are the integration units consumed by the GR/falcon firmware loader. The symbol prefix ties the blob to GF117 selection logic. The data offsets are important because the firmware refers to queue, topology, and MMIO-list fields by fixed addresses.

## Risks

The firmware words are not self-describing C logic. A single altered word can change branch targets, MMIO addresses, or wait behavior. The header is very similar to GK104/GK110 GPC fuc3 variants, but the symbol names and some words/offsets distinguish this family; replacing it with a nearby blob would be risky unless byte-level compatibility is known.

## Test/build signals

Build signal is successful compilation of the including Nouveau firmware table source. Runtime signal is successful GF117 GPC firmware boot, initialization, hub/GPC synchronization, and reliable context save/load. I did not run a kernel build for this research pass.
