# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb3/sge_defs.h

## Purpose

`sge_defs.h` is an automatically generated bitfield definition header for the T3 Scatter Gather Engine. It provides shift, mask, value-construction, flag, and field-extraction macros used to encode/decode SGE context words, response descriptors, free-list descriptors, completion queues, egress contexts, and response queue metadata.

## Important APIs and data structures

This file does not declare C functions or structures. Its API is a macro vocabulary:

- `S_*` macros define bit shifts.
- `M_*` macros define field masks after shifting down.
- `V_*(x)` macros shift caller values into register/descriptor position.
- `G_*(x)` macros extract fields from packed values.
- `F_*` macros define single-bit flags as shifted one-bit values.

Major field groups include:

- Egress context fields: `EC_CREDITS`, `EC_GTS`, `EC_INDEX`, `EC_SIZE`, `EC_BASE_LO`, `EC_BASE_HI`, `EC_RESPQ`, `EC_TYPE`, `EC_GEN`, `EC_UP_TOKEN`, and `EC_VALID`.
- Response queue interrupt/generation fields: `RQ_MSI_VEC`, `RQ_INTR_EN`, and `RQ_GEN`.
- Completion queue fields: `CQ_INDEX`, `CQ_SIZE`, `CQ_BASE_HI`, `CQ_RSPQ`, async notification bits, generation, overflow/error bits, credits, and credit threshold.
- Free-list context and descriptor fields: `FL_BASE_HI`, index low/high, `FL_SIZE`, `FL_GEN`, entry size low/high, congestion threshold, `FL_GTS`, and descriptor generation bits `FLD_GEN1`/`FLD_GEN2`.
- Response descriptor fields: Tx queue credits/GTS bits, SOP/EOP, async notification, free-list GTS bits, immediate-data marker, offload marker, generation bits, response length, free-list selector, and interrupt vector.

## Control flow

There is no executable control flow. Control-flow impact is indirect: callers construct register writes and parse hardware responses using these macros. For example, SGE context initialization routines pack base addresses, sizes, generation bits, and valid bits; response processing extracts Tx completion credits and response lengths; free-list code writes descriptor generation bits.

## Dependencies

The header is standalone behind `_SGE_DEFS_H`. It assumes standard integer-like macro inputs but includes no other files. It is consumed by implementation files that already define the register layouts and data types around these fields.

## Integration points

- `sge.c` uses response descriptor macros such as `F_RSPD_EOP`, `F_RSPD_IMM_DATA_VALID`, `F_RSPD_OFFLOAD`, `G_RSPD_LEN`, and Tx credit extractors to drive packet delivery and queue accounting.
- `t3_hw.c` uses context macros such as `V_EC_*`, `V_FL_*`, `V_CQ_*`, and `V_RQ_*` when programming SGE hardware contexts.
- The macros are part of the hardware/software ABI. They encode the exact layout expected by T3 SGE registers and descriptors.

## Risks

- The file is generated, so manual edits are likely to be overwritten and may diverge from the hardware specification.
- A wrong shift or mask silently corrupts hardware context programming or response parsing; many bugs would surface as DMA failures, queue stalls, or incorrect packet delivery rather than compile errors.
- Some macros operate on host-order integers, while callers often read big-endian descriptor fields first. Callers must convert byte order before applying `G_*` extractors when needed.
- Width assumptions are implicit. Passing values wider than the mask may leak high bits into adjacent fields because `V_*(x)` macros shift without masking.

## Test and build signals

- Build success confirms macro names referenced by `sge.c` and `t3_hw.c` still exist, but it does not prove field correctness.
- Useful static signals are sparse/endian cleanliness in call sites and lack of overflow warnings in context construction.
- Runtime validation comes from successful SGE context initialization, correct response queue generation handling, stable Tx completion credit accounting, and no SGE parity/framing/disabled-response-queue alerts.
