# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/hubgf100.fuc3.h

## Purpose

This header embeds the GF100 hub falcon fuc3 firmware image. The hub firmware coordinates graphics context switching at the global GR level, manages channel context data, performs hub MMIO context work, communicates with GPC firmware, and handles context-switch-related interrupts.

## Important APIs/data structures

- `gf100_grhub_data[]` is the hub data segment. Labelled fields include `hub_mmio_list_head/tail`, `gpc_count`, `rop_count`, `cmd_queue`, `ctx_current`, `chan_data`, `chan_mmio_count`, `chan_mmio_address`, `xfer_data`, and `hub_mmio_list_base`.
- `gf100_grhub_code[]` is the instruction segment.
- Labelled routines include queue and MMIO helpers, `mmctx_size`, `mmctx_xfer`, strand routines, `strand_ctx_init`, `init`, `init_gpc`, `init_gpc_wait`, `main`, channel-switch labels (`chsw_prev_no_next`, `chsw_no_prev`, `chsw_done`), `ih`, firmware-method/other interrupt paths, `ctx_4160s`, `ctx_4160s_wait`, `ctx_4160c`, `ctx_4170s`, `ctx_4170w`, `ctx_mem`, `ctx_load`, `ctx_chan`, `ctx_mmio_exec`, and `ctx_xfer`.

## Control flow

The firmware starts with shared helpers for queues, MMIO access, waits, and MMIO-context transfer. Initialization configures hub state and then initializes GPCs through `init_gpc` and `init_gpc_wait`. The `main` loop handles context-switch decisions, including previous/next channel combinations and save/load cases. Interrupt handling branches through FIFO, context-switch, firmware-method, and other paths. Context operations include register handshakes around `0x4160/0x4170`-style labels, memory wait/load, per-channel MMIO execution, and transfer pre/post stages.

## Dependencies

The header relies on an including C file for `uint32_t`. Runtime dependencies include GF100 hub falcon execution, GR hub registers, channel context memory layout, GPC firmware command queues, and host-populated data fields such as GPC/ROP counts and MMIO-list addresses.

## Integration points

The `gf100_grhub_*` arrays are selected by chip-specific GR firmware setup and loaded as the hub counterpart to the GF100 GPC image. The command queue, `ctx_current`, channel MMIO array, and hub MMIO list base form the host/firmware ABI. The `init_gpc` and barrier paths integrate directly with GPC-side firmware.

## Risks

This is opaque firmware. The GF100 variant contains `ctx_4160*` handling that is not present in the same form in later GK104-style hub images, so cross-family substitution is hazardous. Any change to data offsets can break host initialization, and any instruction-word change can alter branch targets or MMIO handshakes.

## Test/build signals

Build signal is successful compilation of the including Nouveau source. Runtime validation requires hub firmware boot, GPC initialization completion, channel context switching, interrupt handling, and no GR hub/GPC timeout reports. I did not run a kernel build for this research pass.
