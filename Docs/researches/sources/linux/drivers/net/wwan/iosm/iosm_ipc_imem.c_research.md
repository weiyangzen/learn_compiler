# Research: sources/linux/drivers/net/wwan/iosm/iosm_ipc_imem.c

## Purpose
This is the central shared-memory orchestration layer for IOSM. It tracks modem phase, owns channels and pipes, handles IRQ-deferred processing, starts runtime WWAN/MUX/control ports, and coordinates boot, cleanup, timers, and PM callbacks.

## Important APIs/Data Structures
Major exports include `ipc_imem_init`, `ipc_imem_cleanup`, channel allocation/open/close/update helpers, phase helpers, IRQ processing, UL TD submission, timer control, PM wrappers, feature-set messaging, and devlink chip-info triggering. It operates on `struct iosm_imem`, `struct ipc_mem_channel`, and `struct ipc_pipe` from the header.

## Control Flow
Initialization creates MMIO, task queue, protocol shared memory, timers, and possibly devlink flashing if CP is in BOOT. IRQs are debounced into the task queue, where phase is updated, protocol messages are processed, DL TDs are decoded to devlink/trace/WWAN/MUX, UL TD completions free SKBs, and MUX encoding/doorbells are scheduled. Run-state work creates MUX, WWAN, debugfs, and control ports after IPC reaches RUNNING. Cleanup cancels timers/work, deinitializes runtime subsystems, asks CP for IPC_UNINIT if possible, resets channels, and frees protocol/task/MMIO memory.

## Dependencies
It depends on channel config, devlink/flash, MMIO, protocol, task queue, PCIe DMA helpers, MUX, WWAN, port, uevent, trace, and debugfs layers.

## Integration Points
PCIe probe/remove call init/cleanup. IRQ, PM, port, WWAN, MUX, flash, and devlink paths all rendezvous through IMEM channels and task queue callbacks.

## Risks
Phase transitions and timer callbacks are concurrency-sensitive. Channel state mistakes, missed completions, or doorbell timing errors can leak SKBs, deadlock blocking writers, or prevent modem readiness.

## Test/Build Signals
Useful signals are successful probe, ROM/PSI/RUN uevents, MUX/WWAN registration, pipe open/close message completion, IRQ-driven UL/DL traffic, and clean remove without leaked DMA mappings.
