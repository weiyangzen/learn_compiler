# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/ctxnv50.c

## Purpose

This file builds the NV50-family PGRAPH context program and default context-value image. It emits the command-processor program that saves, loads, and swaps graphics contexts, and it lays out the MMIO and transfer strands used by the context-switch engine. The implementation covers NV50 through later pre-Fermi variants with many `device->chipset` branches for register-list shape and default values.

## Important APIs/data structures

- `nv50_grctx_init(struct nvkm_device *device, u32 *size)` allocates a temporary context-program buffer, runs the generator in `NVKM_GRCTX_PROG` mode, uploads the program through registers `0x400324/0x400328`, and returns the byte size of the generated context-values area.
- `nv50_grctx_fill(struct nvkm_device *device, struct nvkm_gpuobj *mem)` reruns the same generator in `NVKM_GRCTX_VALS` mode so default values are written into the supplied GPU object.
- `struct nvkm_grctx` is the central builder state. This file uses `device`, `mode`, `ucode`, `ctxprog_max`, `data`, `ctxprog_len`, `ctxvals_pos`, and `ctxvals_base`.
- The CP instruction and flag macros (`CP_CTX`, `CP_BRA`, `CP_WAIT`, `CP_SET`, `CP_NEWCTX`, `CP_XFER_1`, `CP_XFER_2`, and `CP_FLAG_*`) define the small command language emitted by helper macros/functions from the included context headers.
- Internal constructor helpers split state into broad regions: `nv50_gr_construct_mmio`, `nv50_gr_construct_mmio_ddata`, `nv50_gr_construct_xfer1`, `nv50_gr_construct_xfer2`, many `nv50_gr_construct_gene_*` blocks, and per-unit transfer helpers such as `nv50_gr_construct_xfer_tp` and `nv50_gr_construct_xfer_mpc`.

## Control flow

`nv50_grctx_generate()` is the top-level skeleton. It marks the command processor running, enables transfer switching, branches between save and load paths based on auto/user pending flags, emits setup commands such as `CP_NEWCTX`, waits for status/interrupt/new-context flags, and then enters the common state-swap path.

The common path positions the context stream, saves/restores a small required register at `0x400828`, emits the MMIO register list, then emits the two transfer lists. After a save pass it loops back to check for a pending load. Before exit it clears transient flags, optionally advances next-to-current context state, disables transfer switching, stops the command processor, emits `CP_END`, and pads `ctxvals_pos` by `0x400`.

`nv50_gr_construct_mmio()` emits register ranges and defaults for fixed global blocks, per-ROP blocks, and per-TP/TPC-style blocks. It reads unit topology from MMIO register `0x1540` and heavily branches on chipset classes such as exact `0x50`, `< 0xa0`, `>= 0xa0`, `IS_NVA3F()`, and `IS_NVAAF()`.

`nv50_gr_construct_xfer1()` aligns the values area to 64 dwords, stores that base in `ctxvals_base`, assigns transfer strands, calls the relevant `nv50_gr_construct_gene_*` and per-TP/per-ROP functions, computes the largest strand length, realigns the end, and emits `CP_SET_XFER_POINTER`, `CP_SEEK_1`, and `CP_XFER_1`.

`nv50_gr_construct_xfer2()` follows the same pattern for MPC transfer state. Pre-`0xa0` chips iterate eight strands uniformly; newer chips group TP bits into fewer strands and still inject `FP_INTERPOLANT_CTRL` on strand 0.

## Dependencies

The file includes `ctxnv40.h`, `nv50.h`, and `<subdev/fb.h>`. It depends on low-level Nouveau MMIO and GPU-object helpers such as `nvkm_rd32`, `nvkm_wr32`, and `nvkm_wo32`, plus context-builder helpers/macros supplied by the included context headers (`cp_*`, `gr_def`, `xf_emit`, and related emitters). Runtime behavior also depends on `struct nvkm_device` chipset and topology registers.

## Integration points

The exported entry points are used by NV50 graphics-engine bring-up to install the context program and initialize each channel context image. The generated program is consumed directly by PGRAPH microcode/hardware through the `0x400324/0x400328` upload path. The generated context-values layout must stay in sync with the command program because transfer pointers and strand sizes are positional.

## Risks

Most register addresses and default values are hardware-contract data. Small edits can produce hangs, flicker, corrupt channel switches, or chipset-specific regressions. The same generator runs in program and values modes, so any mismatch between emitted CP operations and `ctxvals_pos` accounting can silently corrupt the context image. The many chipset conditionals also make it easy to fix one GPU family while breaking another.

## Test/build signals

This file is not standalone; it is validated by building the Nouveau kernel driver for configurations that include NV50 graphics support. Useful runtime signals are successful graphics-engine initialization, successful channel creation, context switching under load, suspend/resume, and absence of PGRAPH context-switch timeouts. I did not run a kernel build for this research pass.
