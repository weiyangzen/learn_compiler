# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/hubgk104.fuc3.h

## Purpose

This header embeds the GK104 hub fuc3 firmware image. It is the global GR hub counterpart to the GK104 GPC firmware and coordinates context switching, channel MMIO execution, GPC initialization/barriers, memory handshakes, and interrupt handling.

## Important APIs/data structures

- `gk104_grhub_data[]` contains hub MMIO-list pointers, `gpc_count`, `rop_count`, `cmd_queue`, `ctx_current`, channel MMIO metadata, transfer data, and `hub_mmio_list_base`.
- `gk104_grhub_code[]` contains the firmware instruction words.
- Labelled routines include queue and MMIO helpers, `mmctx_size`, `mmctx_xfer`, strand setup, `init`, `init_gpc`, `main`, channel-switch labels, `ih`, firmware-method/other interrupt handling, `ctx_4170s`, `ctx_4170w`, `ctx_redswitch`, `ctx_86c`, `ctx_mem`, `ctx_load`, `ctx_chan`, `ctx_mmio_exec`, `ctx_mmio_loop`, and `ctx_xfer`.

## Control flow

The code image first defines primitive queue/MMIO/wait and MMIO context routines. Initialization sets up the hub and waits for GPC initialization. The `main` loop handles context-switch state, including previous/next channel decisions and save/load cases. Interrupt handling routes FIFO, context-switch, firmware-method, and other events. The context path performs register handshakes, memory wait/load, channel MMIO list execution, transfer execution, and post-transfer cleanup.

## Dependencies

The C dependency is the including source providing `uint32_t` and selecting the array. Runtime dependencies are GK104 hub falcon execution, matching GK104 GPC firmware, GR hub registers, channel context memory, and host-populated data fields.

## Integration points

The `gk104_` arrays are the firmware selection symbols for GK104-class GR setup. The data segment is an ABI with host setup code. The hub image integrates with GPC images through command queues, barriers, and context-transfer synchronization labels such as `init_gpc_wait` and `hub_barrier`-related flow.

## Risks

This file is similar to GF117/GK110 hub images but has GK104-specific encoded branch targets and label offsets. Editing comments does not change behavior, but editing words or inserting values can break all downstream branch addresses. Pairing this with the wrong GPC image or wrong host data layout can deadlock context switching.

## Test/build signals

Build validation is successful compilation in the Nouveau GR firmware source that includes it. Runtime validation is GK104 firmware boot, GPC init completion, stable channel context switching, and no hub/GPC synchronization faults. I did not run a kernel build for this research pass.
