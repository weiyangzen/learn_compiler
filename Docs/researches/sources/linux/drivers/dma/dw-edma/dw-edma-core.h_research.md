# Research: sources/linux/drivers/dma/dw-edma/dw-edma-core.h

## Purpose
- Declares the shared data structures, enums, inline helpers, and backend-ops interface for the DesignWare eDMA subsystem.
- Defines the private ABI between the common eDMA core, backend register implementations, and transport/platform glue.

## Important APIs/Data Structures
- Core enums `dw_edma_dir`, `dw_edma_request`, `dw_edma_status`, and `dw_edma_xfer_type` define channel direction, control requests, runtime state, and transfer flavor.
- Descriptor state is encoded in `struct dw_edma_burst`, `struct dw_edma_chunk`, `struct dw_edma_desc`, and `struct dw_edma_transfer`.
- Runtime controller state uses `struct dw_edma_chan`, `struct dw_edma_irq`, and `struct dw_edma`, including the DMA Engine device, IRQ fanout, and backend-ops pointer.
- `struct dw_edma_core_ops` is the central backend contract for `off`, `ch_count`, `ch_status`, `handle_int`, `start`, `ch_config`, optional debugfs, optional emulated-IRQ ack, and doorbell-offset reporting.
- Inline helpers like `dchan2dw_edma_chan()`, `dw_edma_core_start()`, and `dw_edma_core_handle_int()` centralize object conversion and ops dispatch.

## Control Flow
- The header does not execute logic directly, but it shapes control flow in the rest of the subsystem by defining how the core calls backend hooks and how descriptors are represented in memory.
- Most inline functions are thin wrappers around `dw->core` indirection, enforcing the backend abstraction boundary used during probe, transfer start, and interrupt handling.

## Dependencies
- Depends on DMA Engine, `virt-dma`, MSI types, and the public `<linux/dma/edma.h>` platform contract.
- Requires matching definitions in the backend source files and the platform/PCIe transport layer.

## Integration Points
- Included by `dw-edma-core.c`, the v0 and HDMA backend files, and transport code that needs access to channel and controller internals.
- Encodes the expectations that the PCIe or platform layer must satisfy when filling `struct dw_edma_chip`.

## Risks
- Struct layout changes here ripple across all backend and core code because container conversions and embedded objects are pervasive.
- The ops table is not optional in practice; partial implementations can compile but leave probe-time or runtime crashes if the core calls missing hooks.
- `EDMA_LL_SZ` is part of linked-list sizing logic, so changing it without matching hardware-format updates would break transfer chunking.

## Test/Build Signals
- Compile success across `dw-edma-core.c`, `dw-edma-pcie.c`, and both backend implementations is the main build signal.
- Runtime signals are indirect: channel counts, IRQ dispatch, descriptor sizing, and debugfs hookup all depend on these declarations remaining coherent.
