# Research: sources/linux/include/linux/fsl/bestcomm/bestcomm_priv.h

## Purpose
`bestcomm_priv.h` defines private BestComm engine internals used by the core driver and task support layer, not by ordinary device drivers.

## Important APIs/Data Structures
It defines engine resource limits and alignment constants for task descriptor tables, context, variables, increments, and FDT. `struct bcom_tdt` maps a task descriptor table entry. `struct bcom_engine` stores device tree node, SDMA registers, SRAM-backed tables, and a spinlock. `struct bcom_task_header` describes task images with `BCOM_TASK_MAGIC`. Numerous descriptor, pragma, initiator, and initiator-priority macros encode BestComm task programs.

## Control Flow
The engine driver loads task images, places tables in SRAM, configures task pragmas and initiators, and coordinates hardware through the global `bcom_eng`.

## Dependencies
It includes spinlock, device tree, architecture I/O and MPC52xx headers, plus local `sram.h`.

## Integration Points
BestComm core, SRAM allocator, generated task images, and task-specific wrappers such as ATA/FEC/gen_bd rely on these internals.

## Risks
This header exposes hardware-programming constants; wrong alignment, initiator, or pragma values can make DMA tasks fail or corrupt memory.

## Test/Build Signals
BestComm engine build, task-image loading, SRAM allocation, task start/stop, and all task-specific transfer tests exercise this private contract.
