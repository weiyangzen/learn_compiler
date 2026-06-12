# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_imem.h

## Purpose
This header defines the shared-memory state model for IOSM: modem phases, channels, pipes, doorbell identifiers, timeouts, and the `iosm_imem` aggregate used across the driver.

## Important APIs/Data Structures
`struct ipc_pipe` describes transfer descriptor rings and DMA/SKB bookkeeping for one UL or DL pipe. `struct ipc_mem_channel` pairs UL and DL pipes with channel type, state, and queues. `enum ipc_phase` maps CP execution stages to AP-side lifecycle phases. `struct iosm_imem` holds MMIO, protocol, task queue, WWAN, MUX, PCIe, devlink, channels, timers, completions, flags, and worker state. The header exports IMEM init/cleanup, IRQ, PM, channel, pipe, timer, phase, and feature-message helpers.

## Control Flow
Consumers allocate and update channel definitions, open active pipe pairs, queue UL SKBs, trigger delayed doorbells, and close or clean channels during shutdown. Phase helpers guide whether boot, flash, runtime, crash, or coredump behavior is valid.

## Dependencies
It includes Linux SKB support and IOSM MMIO, PCIe, uevent, WWAN, and task queue headers. Other modules include it to access the main driver state.

## Integration Points
This is the common contract for `iosm_ipc_imem.c`, IMEM ops, protocol, mux, port, flash/devlink, PCIe, IRQ, and PM code.

## Risks
Many fields are shared across IRQ tasklet, workqueue, timer, and user-facing paths. Any ABI change to channel or pipe state requires synchronized protocol and MUX changes.

## Test/Build Signals
Compile errors expose API drift. Runtime confidence comes from valid phase strings, stable channel counts, correct UL/DL pipe setup, and successful suspend/resume and cleanup cycles.
