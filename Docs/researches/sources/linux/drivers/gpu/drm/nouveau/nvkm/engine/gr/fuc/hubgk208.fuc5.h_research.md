# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/hubgk208.fuc5.h

## Purpose

This header embeds the GK208 hub falcon firmware image using fuc5 encoding. It coordinates global graphics context switching, hub MMIO context transfer, channel context MMIO execution, interrupt handling, and synchronization with GK208 GPC firmware.

## Important APIs/data structures

- `gk208_grhub_data[]` contains hub MMIO-list head/tail, `gpc_count`, `rop_count`, `cmd_queue`, `ctx_current`, `chan_data`, `chan_mmio_count`, `chan_mmio_address`, `xfer_data`, and `hub_mmio_list_base`.
- `gk208_grhub_code[]` contains fuc5 instruction words.
- Labelled routines include queue helpers, MMIO read/write/wait helpers, `mmctx_size`, `mmctx_xfer`, strand helpers, `init`, `init_gpc`, `init_gpc_wait`, `main`, channel-switch branches, `ih`, `ctx_4170s`, `ctx_4170w`, `ctx_redswitch`, `ctx_86c`, `ctx_mem`, `ctx_load`, `ctx_chan`, `ctx_mmio_exec`, and `ctx_xfer`.

## Control flow

The firmware begins with primitive service routines, then initializes hub and GPC state. The `main` loop evaluates whether a context switch, channel context operation, or context save/load path is pending. Interrupt handling branches through FIFO, context-switch, firmware-method, and other paths. Context load/save flow performs red-switch delay, memory wait/load, channel MMIO execution, transfer execution, post-transfer MMIO handling, and final completion.

## Dependencies

The header has no local includes and requires `uint32_t` from the including source. Runtime dependencies include fuc5-compatible hub falcon execution, GK208 GR hub registers, host-populated data fields, and compatible GPC-side firmware.

## Integration points

The `gk208_` arrays are selected by GK208 firmware setup. The fixed data offsets are shared with host setup code, while command queue and barrier behavior are shared with the GPC image. Because this is a hub image, it also integrates with channel context memory through `ctx_current` and `chan_mmio_*`.

## Risks

This fuc5 hub image is shorter than fuc3 GK104/GK110 hub images and uses a different instruction encoding. Similar labels do not imply binary compatibility. Altering data offsets or instruction words can break channel switching globally, not just one GPC.

## Test/build signals

Build validation is successful compilation of the Nouveau source that includes this header. Runtime validation is GK208 hub firmware boot, GPC initialization, working context switches, and no hub transfer or interrupt handling timeouts. I did not run a kernel build for this research pass.
