# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/gpcgk110.fuc3.h

## Purpose

This header embeds the GK110 GPC fuc3 firmware image. It provides the GPC falcon data and code arrays used for GK110 graphics-context initialization, MMIO context transfer, strand scheduling, interrupt response, and hub/GPC synchronization.

## Important APIs/data structures

- `gk110_grgpc_data[]` contains fixed-offset fields for GPC, TPC, and unknown MMIO lists; topology (`gpc_id`, `tpc_count`, `tpc_mask`, `unk_count`, `unk_mask`); and `cmd_queue`.
- `gk110_grgpc_code[]` contains the executable microcode words.
- Labelled routines include queue helpers, MMIO read/write helpers, wait helpers, `mmctx_size`, `mmctx_xfer`, `mmctx_exec_loop`, strand routines, `strand_ctx_init`, `ctx_init_strand_loop`, `init`, `init_unk_loop`, `main`, `ih`, `hub_barrier_done`, `ctx_redswitch`, and context-transfer stages.

## Control flow

The firmware's first section provides common service routines, then context-size and transfer primitives. Strand setup routines initialize context segments for each relevant unit. The `init` and `init_unk_loop` labels configure runtime state. The later `wait`/`main` loop processes normal command queue work, interrupts, hub barrier notifications, red-switch delay, and context-transfer work until the transfer path reaches `ctx_xfer_done`.

## Dependencies

The header has no local includes and assumes `uint32_t` is already defined. Runtime dependencies are GK110 falcon execution semantics, GK110 graphics MMIO behavior, a matching hub firmware image, and host code that populates the data array fields consistently.

## Integration points

The `gk110_` arrays are selected by chip-specific GR firmware setup. The data offsets are consumed directly by the microcode, so host-side setup must write fields at the expected locations. Queue and barrier fields integrate this GPC firmware with the hub firmware.

## Risks

The comments provide labels but do not protect control flow; the real entry points and branch targets are numeric words. The file is similar to GK104 but has GK110-specific symbols and differences, so copy/paste or deduplication can accidentally change the selected firmware image. Any change requires hardware validation, not just C compilation.

## Test/build signals

Expected build signal is successful compilation of the Nouveau GR firmware table using this header. Runtime signals are successful GK110 firmware load, GPC init completion, context-switch stability, and absence of falcon trap or GR timeout reports. I did not run a kernel build for this research pass.
