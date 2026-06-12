# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/gpcgf100.fuc3.h

## Purpose

This header embeds the GF100 GPC falcon microcode image as C arrays. It provides the data segment and instruction segment used by the graphics GPC-side firmware for MMIO context sizing, context transfer, strand setup, initialization, interrupt handling, and coordination with the hub firmware.

## Important APIs/data structures

- `gf100_grgpc_data[]` is the data image. Its labelled fields include `gpc_mmio_list_head`, `gpc_mmio_list_tail`, `tpc_mmio_list_head`, `tpc_mmio_list_tail`, `unk_mmio_list_head`, `unk_mmio_list_tail`, `gpc_id`, `tpc_count`, `tpc_mask`, and `cmd_queue`.
- `gf100_grgpc_code[]` is the instruction image. It is static `uint32_t` microcode words with labels preserved in comments.
- Important labelled routines include queue helpers, `nv_rd32`, `nv_rd32_wait`, `nv_wr32`, `nv_wr32_wait`, `mmctx_size`, `mmctx_xfer`, `strand_wait`, `strand_pre`, `strand_post`, `strand_set`, `strand_ctx_init`, `init`, `main`, `ih`, `hub_barrier_done`, `ctx_redswitch`, and `ctx_xfer`.

## Control flow

The code image starts with common queue and MMIO primitives, then provides MMIO-context sizing and transfer routines. Strand routines prepare, set, and post context strands. The `init` block initializes GPC/TPC state from the data image. The `main` loop waits for work, distinguishes normal idle handling from context transfer, and dispatches to interrupt handling (`ih`) or context-transfer paths. The context-transfer section performs red-switch delay handling and save/load style transfer, then reaches `ctx_xfer_done`.

## Dependencies

The header has no C includes of its own and assumes the including translation unit has already made `uint32_t` available. The data/code arrays are raw firmware assets; their semantics depend on the falcon execution environment, graphics MMIO registers, and hub-side firmware protocol.

## Integration points

The symbol names identify this as the GF100 GPC firmware variant. It is intended to be selected by the surrounding Nouveau GR/falcon loader for GF100-class hardware and loaded together with a matching hub firmware image. The `cmd_queue`, GPC/TPC topology fields, and MMIO-list offsets are the firmware-facing integration contract.

## Risks

The array contents are opaque machine code. Reformatting is harmless only if values and order stay byte-identical. Changing offsets, labels, or words can break firmware entry points, context-switch sequencing, or hub/GPC synchronization. This GF100 variant has a shorter data layout than later variants because it lacks the explicit `unk_count` and `unk_mask` fields seen in newer GPC headers.

## Test/build signals

Build validation is that the including Nouveau source compiles with this static array visible exactly once. Runtime validation requires GF100 graphics initialization, GPC firmware boot, successful context switches, and no falcon or PGRAPH context-transfer faults. I did not run a kernel build for this research pass.
