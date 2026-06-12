# Research: sources/linux/drivers/infiniband/hw/erdma/erdma.h

## Purpose
This is the central ERDMA private driver header. It defines device-level, event-queue, command-queue, interrupt, resource-control, and attribute structures, plus register access helpers and prototypes shared by the ERDMA implementation files.

## Important APIs/Data Structures
- `struct erdma_dev` embeds `struct ib_device`, PCI and netdev handles, BAR mappings, attributes, command queue, AEQ/CEQs, xarrays, resource bitmaps, DMA pools, workqueue, and protocol type.
- `struct erdma_cmdq`, `struct erdma_cmdq_sq`, `struct erdma_cmdq_cq`, and `struct erdma_comp_wait` define the synchronous command submission/completion infrastructure.
- `struct erdma_eq` and `struct erdma_eq_cb` describe hardware event queues and completion-event queue interrupt callbacks.
- `struct erdma_devattr` stores firmware-derived limits and capability flags.
- `struct erdma_resource_cb` stores bitmap-backed IDs for PDs, STAG indexes, and AHs.
- Inline helpers provide queue indexing, `ib_device` to `erdma_dev` conversion, and MMIO read/write wrappers.

## Control Flow
The header has no standalone control flow, but it defines the state layout used throughout initialization, interrupts, command posting, and verbs handling. Queue helpers wrap ring indexes by depth and shift to locate WQEs, CQEs, or EQEs.

## Dependencies
- Includes Linux bitfield, netdevice, PCI, xarray, and RDMA verbs headers.
- Includes `erdma_hw.h` for register offsets, command layouts, descriptor sizes, and masks.
- Declares cross-file APIs implemented by `erdma_cmdq.c`, `erdma_eq.c`, and other ERDMA files.

## Integration Points
- `erdma_main.c` allocates and initializes `struct erdma_dev`, its resource callbacks, command queues, EQs, and protocol-specific RDMA ops.
- `erdma_cmdq.c`, `erdma_eq.c`, `erdma_cq.c`, and `erdma_qp.c` operate directly on these shared structures.
- `erdma_cm.c` uses `erdma_dev` fields such as `cep_list`, `lock`, and protocol attributes through included headers.

## Risks
- Shared state such as `cmdq.state`, xarrays, resource bitmaps, and CEP lists needs strict locking discipline across files.
- `get_queue_entry()` assumes power-of-two queue depths because it masks `idx` by `depth - 1`.
- MMIO helpers do no bounds checking; callers must use valid register offsets from `erdma_hw.h`.

## Test/Build Signals
- Compile-time signal comes from all ERDMA objects agreeing on shared structure fields and prototypes.
- Runtime signal includes successful probe, command queue operation, EQ interrupt handling, and verbs operations that use xarrays and resource bitmaps.
