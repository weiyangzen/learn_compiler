# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/gpcgk208.fuc5.h

## Purpose

This header embeds the GK208 GPC firmware image using the fuc5 instruction encoding. It supplies the GPC-side data and instruction arrays for context initialization, MMIO context transfer, strand handling, interrupt handling, and synchronization with hub firmware.

## Important APIs/data structures

- `gk208_grgpc_data[]` contains GPC/TPC/unknown MMIO-list pointers, topology fields (`gpc_id`, `tpc_count`, `tpc_mask`, `unk_count`, `unk_mask`), and `cmd_queue`.
- `gk208_grgpc_code[]` contains fuc5 microcode words.
- Labelled routines include queue helpers, `nv_rd32`, `nv_rd32_wait`, `nv_wr32`, `nv_wr32_wait`, wait helpers, `mmctx_size`, `mmctx_xfer`, `mmctx_stop`, strand helpers, `strand_ctx_init`, `ctx_init_strand_loop`, `init`, `init_unk_loop`, `main`, `ih`, `hub_barrier_done`, `ctx_redswitch`, and context-transfer labels.

## Control flow

The code image follows the common pattern of service routines, MMIO context routines, strand setup, initialization, then a wait/main loop. The `main` loop reacts to command or interrupt events, delegates interrupt handling through `ih`, coordinates with hub barrier completion, applies red-switch delay, and executes context-transfer work through `ctx_xfer`, `ctx_xfer_not_load`, `ctx_xfer_post`, and `ctx_xfer_done`.

## Dependencies

The header assumes `uint32_t` is in scope and has no standalone include guard. At runtime, it depends on fuc5-compatible GPC falcon execution, GK208 graphics registers, host-populated data fields, and compatible hub-side firmware.

## Integration points

The `gk208_` symbols are selected by the Nouveau GR firmware loader for GK208-family hardware. The data segment is a fixed firmware ABI: queue positions, topology masks, and MMIO-list offsets must match what the host writes and what the microcode expects.

## Risks

This is machine-code data. Unlike fuc3 variants, it uses fuc5 encoding and has shorter code than the GM107 fuc5 GPC image. It should not be mechanically substituted for another family even when labels look similar. Any changes to word order or constants can corrupt branch targets or register operations.

## Test/build signals

Build signal is compilation of the including Nouveau code. Runtime signal is successful GK208 GR firmware boot, GPC initialization, hub synchronization, context-switch operation, and no context-transfer timeouts. I did not run a kernel build for this research pass.
