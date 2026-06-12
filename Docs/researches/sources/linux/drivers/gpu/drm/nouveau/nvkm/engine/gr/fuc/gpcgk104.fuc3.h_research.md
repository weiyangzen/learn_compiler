# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/gpcgk104.fuc3.h

## Purpose

This header contains the GK104 GPC-side fuc3 firmware image for Nouveau graphics context management. It embeds the data and code arrays used by the GPC falcon to initialize unit state, communicate with the hub firmware, and execute graphics context transfers.

## Important APIs/data structures

- `gk104_grgpc_data[]` stores firmware data fields: GPC/TPC/unknown MMIO-list heads and tails, `gpc_id`, `tpc_count`, `tpc_mask`, `unk_count`, `unk_mask`, and `cmd_queue`.
- `gk104_grgpc_code[]` stores the instruction words.
- Labelled routines cover queue operations, MMIO access with wait variants, `mmctx_size`, `mmctx_xfer`, disabled-base/multi paths, strand setup, context-strand initialization, `init`, `init_unk_loop`, `wait`, `main`, `ih`, hub barrier completion, red-switch sequencing, and context transfer.

## Control flow

The firmware begins with reusable subroutines, computes and executes MMIO context transfers, then manages strands used for context save/load. The `init` path prepares per-unit state, including looping over unknown-unit entries. The `main` path waits for commands or interrupts, distinguishes context-transfer work from other events, handles hub barrier completion, delays around red-switch operations, and branches through load/save transfer paths before completing at `ctx_xfer_done`.

## Dependencies

This header relies on the including C file for `uint32_t` and for selecting/loading the arrays. Runtime dependencies include the GK104 GPC falcon ISA, graphics MMIO layout, hub firmware protocol, and correctly populated topology fields.

## Integration points

The `gk104_` symbol prefix is the primary C integration point for chip-specific firmware selection. The data segment's fixed offsets are an ABI between host-side setup code and the firmware. It must be paired with the corresponding hub firmware family so queue, barrier, and context-transfer protocols agree.

## Risks

The code is opaque microcode, not portable C. Branch targets are encoded in the words and reflected only by comments, so any value insertion/removal shifts semantic addresses. This file is close to GF117 and GK110 variants, but exact symbol names and some machine words differ; treating them as interchangeable can break chip-specific behavior.

## Test/build signals

Build validation is successful compilation wherever this header is included. Runtime validation requires GK104 GR firmware boot, no hub/GPC handshake failures, stable channel context switching, and no MMIO-context transfer timeouts. I did not run a kernel build for this research pass.
