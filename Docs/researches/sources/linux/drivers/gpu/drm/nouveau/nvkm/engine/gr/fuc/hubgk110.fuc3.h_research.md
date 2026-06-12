# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/hubgk110.fuc3.h

## Purpose

This header embeds the GK110 hub fuc3 firmware image. It provides the global graphics hub firmware used for GK110 context-switch control, GPC startup coordination, channel MMIO context execution, memory handshakes, and interrupt processing.

## Important APIs/data structures

- `gk110_grhub_data[]` contains fixed-offset fields for hub MMIO-list head/tail, `gpc_count`, `rop_count`, `cmd_queue`, `ctx_current`, channel MMIO state, transfer data, and `hub_mmio_list_base`.
- `gk110_grhub_code[]` contains the executable microcode.
- Labelled routines include queue helpers, MMIO helpers, wait helpers, `mmctx_size`, `mmctx_xfer`, strand helpers, `strand_ctx_init`, `init`, `init_gpc`, `init_gpc_wait`, `main`, channel-switch branches, `ih`, `ctx_4170s`, `ctx_4170w`, `ctx_redswitch`, `ctx_mem`, `ctx_load`, `ctx_chan`, `ctx_mmio_exec`, and `ctx_xfer`.

## Control flow

The firmware defines shared primitives, initializes hub and GPC state, and then loops in `main` waiting for context-switch or channel-related work. It handles previous/next channel combinations, save/load transitions, and interrupt subcases. Context load/save flow includes GR register handshakes, memory readiness waits, per-channel MMIO list execution, transfer pre/execution/post sections, and completion branches.

## Dependencies

The header assumes the including source defines `uint32_t`. Runtime dependencies are the GK110 hub falcon environment, matching GPC firmware, GR hub register map, and host setup code that fills the data fields consistently.

## Integration points

The `gk110_` symbols provide chip-specific firmware selection. The hub image integrates with host channel context allocation through `ctx_current`, `chan_data`, and `chan_mmio_*` fields, and with GPC firmware through command queues and barrier synchronization.

## Risks

GK110 is close to GK104 in this subset, but the binary words and branch targets are still chip-specific. The no-guard static-array style means accidental multiple inclusion can create duplicate static symbols in one translation unit. Functional changes cannot be assessed by C tests alone; they need hardware context-switch validation.

## Test/build signals

Build signal is successful Nouveau compilation with GK110 GR firmware support. Runtime signals are successful hub/GPC firmware boot, GPC init wait completion, reliable channel switches, and no context-switch timeout or interrupt handling regressions. I did not run a kernel build for this research pass.
