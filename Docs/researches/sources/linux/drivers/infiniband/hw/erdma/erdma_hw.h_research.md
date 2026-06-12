# Research: sources/linux/drivers/infiniband/hw/erdma/erdma_hw.h

## Purpose
This header defines the ERDMA hardware ABI: PCI BAR layout, MSI-X constants, register offsets, doorbell encodings, page and queue sizes, command queue opcodes, command request structures, WQE/CQE/EQE layouts, device capability masks, protocol type, opcodes, completion statuses, and vendor errors.

## Important APIs/Data Structures
- PCI and BAR constants include 64-bit DMA width, function/MSI-X BAR indexes, BAR mask, and vector counts.
- Register offsets cover device control/status, command queue, AEQ/CEQ, netdev MAC, stats, and doorbell spaces.
- Command request structs define create/destroy EQ/CQ/QP/AH, modify/query QP, register/deregister MR, reflush, query, set GID, configure MTU, configure device, and external doorbell operations.
- Data-path structures include `struct erdma_cqe`, `struct erdma_sge`, `struct erdma_rqe`, and send/RDMA/atomic/reg-MR SQE variants.
- Enums define protocol type, command submodules/opcodes, QP type, network type, GID operations, data-path opcode, WC status, and vendor error code.

## Control Flow
The header is declarative. Runtime files pack fields into these structures using `FIELD_PREP()` and masks, then post them to hardware through command queues or data-path doorbells. Completion and event handlers unpack CQE/EQE fields with the corresponding masks.

## Dependencies
- Includes kernel integer, ethernet address, and bit macro context.
- Used by `erdma.h`, `erdma_main.c`, `erdma_cmdq.c`, `erdma_cq.c`, `erdma_eq.c`, `erdma_qp.c`, and CM/QP transition code.

## Integration Points
- `erdma_main.c` uses register offsets and capability masks for probe, init, query, device config, and stats setup.
- `erdma_cmdq.c` uses command header masks, command queue sizes, CQE masks, and register offsets.
- `erdma_eq.c` uses EQ command structs and AEQ/CEQ masks.
- `erdma_qp.c` uses SQE/RQE layouts, opcodes, doorbell masks, QP modify requests, and state command masks.
- `erdma_cq.c` maps hardware opcodes/statuses defined here to RDMA core completions.

## Risks
- Any mismatch between these packed layouts and firmware ABI affects all resource creation and data-path operation.
- Several fields encode log2 depths or page shifts; callers must pass values in the expected representation.
- Endianness is mixed across structures (`__be*`, `__le*`, host-packed command fields), so call sites must convert consistently.
- The Makefile builds additional verbs code that also depends on this header; changes here have broad blast radius.

## Test/Build Signals
- Compile-time signal catches missing masks and struct members, but not semantic ABI drift.
- Runtime validation includes successful probe, device capability query, EQ/CQ/QP/MR/AH command execution, data-path send/receive/RDMA operations, and correct CQE/EQE decoding.
