# Research: sources/linux/drivers/infiniband/hw/irdma/defs.h

## Purpose

`defs.h` is the hardware-format definition header for the IRDMA shared control and queue code. It defines protocol constants, resource limits, CQP operation IDs, WQE opcodes, qword bit masks, queue context fields, completion/event formats, ring-management macros, alignment requirements, WQE sizes, and endian-safe access helpers. It is the compact contract that lets code such as `ctrl.c` translate software objects into hardware-visible descriptors.

## Important APIs and Data Structures

The most important API-like elements are macros and small inline helpers rather than C functions:

- `enum irdma_protocol_used` and `enum icrdma_protocol_used` identify protocol selection values for any/iWARP-only/RoCE-only operation.
- `enum irdma_cqp_op_type` defines software CQP command IDs used by command dispatch.
- `IRDMA_CQP_OP_*` defines hardware CQP SQ opcodes placed into WQEs.
- `IRDMAQP_OP_*` defines QP SQ data-path opcodes such as RDMA write/read/send, bind MW, fast register, local invalidate, atomics, NOP, and RTS AE generation.
- `IRDMA_CQPSQ_*`, `IRDMAQPC_*`, `IRDMAQPSQ_*`, `IRDMAQPRQ_*`, `IRDMA_CQ_*`, `IRDMA_CEQE_*`, and `IRDMA_AEQE_*` masks define the qword-level layouts for CQP WQEs, QP host contexts, QP SQ/RQ WQEs, completions, CEQEs, and AEQEs.
- `FLD_LS_64()`, `FLD_RS_64()`, `FLD_LS_32()`, and `FLD_RS_32()` use device-provided shift/mask tables for fields whose position varies by hardware generation.
- Ring macros such as `IRDMA_RING_INIT()`, `IRDMA_RING_MOVE_HEAD()`, `IRDMA_RING_MOVE_TAIL()`, `IRDMA_RING_FULL_ERR()`, `IRDMA_RING_USED_QUANTA()`, and `IRDMA_SQ_RING_FREE_QUANTA()` implement common circular queue bookkeeping.
- `set_64bit_val()`, `set_32bit_val()`, `get_64bit_val()`, and `get_32bit_val()` are inline little-endian accessors for hardware WQEs and context memory.

The header also defines alignment masks/enums (`IRDMA_Q_ALIGNMENT_M`, `IRDMA_CQP_ALIGNMENT`, etc.), WQE sizes (`enum irdma_qp_wqe_size`), work-scheduler node operations (`enum irdma_ws_node_op`), QP states, TCP states, AE source encodings, feature flags, invalid push-page values, statistic counter masks, and HMC/FPM query/commit field masks.

## Control Flow

`defs.h` does not own runtime control flow, but it shapes the control flow of users. A typical WQE builder allocates a descriptor, writes fields with `set_64bit_val()`, combines constants with `FIELD_PREP()` or `FLD_LS_*()`, calls a DMA write barrier, sets an opcode and valid bit such as `IRDMA_CQPSQ_WQEVALID`, and rings a doorbell. Completion code reverses that process with `get_64bit_val()`, valid/polarity masks, error masks, operation-return fields, and ring movement macros.

Ring-control macros encode a common producer/consumer model. Head movement checks capacity, tail movement consumes completed entries, and polarity is handled by caller code when indices wrap. SQ-specific macros reserve extra space (`257` quanta) compared with generic rings, matching send-queue hardware requirements.

Generation-sensitive control is supported through duplicated or alternate masks. Examples include Gen3 IRD encodings, Gen3 AEQE fields, Gen1 UDA/L4 and fragment layouts, and dynamic `FLD_LS_*`/`FLD_RS_*` accessors for fields whose masks are supplied by the device.

## Dependencies

The header depends on Linux kernel bit and endian infrastructure available through included driver headers: `BIT()`, `BIT_ULL()`, `GENMASK()`, `GENMASK_ULL()`, `cpu_to_le64()`, `cpu_to_le32()`, `le64_to_cpu()`, `le32_to_cpu()`, and fixed-width kernel types.

It assumes callers provide structures with `head`, `tail`, and `size` members for ring macros, and that `dev->hw_shifts[]` and `dev->hw_masks[]` contain indexed field metadata for `FLD_LS_*` and `FLD_RS_*`. It also assumes hardware memory is represented as `__le64` or `__le32` arrays addressed by byte offsets.

`ctrl.c` is the primary visible consumer in this work item, but the constants are broadly designed for the IRDMA driver’s control queue, QP data path, event queues, HMC setup, and statistics paths.

## Integration Points

The CQP command dispatch in `ctrl.c` depends on `enum irdma_cqp_op_type` for software operation selection and on `IRDMA_CQP_OP_*` opcodes for the hardware WQE header. The relationship is intentionally not one-to-one in value space: software operation IDs are driver-internal command selectors, while hardware opcodes are encoded into WQEs.

QP context builders use `IRDMAQPC_*` fields to place protocol, queue, TCP, RoCE, PD, CQ, stats, TPH, QoS, push-mode, and local/remote address state into host context memory. Send WQE builders use `IRDMAQPSQ_*` and `IRDMAQPRQ_*` fields to encode data-path work requests and fast registration.

Completion and event processing use `IRDMA_CQ_*`, `IRDMA_CCQ_*`, `IRDMA_CEQE_*`, and `IRDMA_AEQE_*` masks to decode hardware-owned entries. HMC/FPM initialization uses `IRDMA_QUERY_FPM_*`, `IRDMA_COMMIT_FPM_*`, and update-SD masks. Statistics code uses `IRDMA_MAX_STATS_*` masks and maps from hardware byte/bit offsets.

The ring macros are integrated into CQP SQ, CQ, CEQ, AEQ, and UK-layer queue handling. The endian helpers are integrated anywhere a hardware descriptor or context qword is read or written.

## Risks

Because this header defines hardware ABI details, any incorrect constant can break runtime behavior while still compiling cleanly. Field overlap, stale generation-specific masks, or a mismatched opcode can cause hardware command rejection, corrupted contexts, lost completions, or subtle protocol failures.

Some definitions intentionally alias values, which can be surprising. `IRDMA_QP_STATE_CLOSING` and `IRDMA_QP_STATE_SQD` both map to `3`, and `IRDMA_CQP_OP_GEN_AE` shares the value `0x22` with `IRDMA_CQP_OP_FLUSH_WQES`. Callers must rely on the proper command context, not only numeric opcode uniqueness.

Ring macros evaluate arguments multiple times and mutate fields directly. They should only be used with simple lvalue ring objects and under the appropriate lock or serialization chosen by the caller. SQ ring macros also encode a large reserved-area assumption that must stay aligned with hardware and UK-layer queue sizing.

`FLD_LS_*` and `FLD_RS_*` depend on correct `field##_S` and `field##_M` indexes into device arrays. A missing or wrong index definition in the wider driver would corrupt fields without obvious local type checking.

The inline accessors accept byte offsets but index arrays by shifting the offset. Callers must pass aligned offsets for the target width; the helpers do not validate alignment or bounds.

## Test and Build Signals

Build signals are mostly compile-time: all masks must be valid constant expressions, enum values must be available to switch statements, and every `field##_S`/`field##_M` use must resolve to an index name known in the wider driver.

Runtime signals come from consumers. Successful CQP WQE submission and completion, correct AEQ/CEQ/CQ decoding, stable ring head/tail behavior, and valid QP context creation are the practical validation for this header.

Useful targeted checks include ring wraparound and full/empty behavior, little-endian read/write round trips for WQE buffers, hardware-generation branches that use Gen1 versus Gen2/Gen3 masks, CQP opcode dispatch coverage, deferred/out-of-order completion decoding, and statistics counter extraction including rollover masks.
