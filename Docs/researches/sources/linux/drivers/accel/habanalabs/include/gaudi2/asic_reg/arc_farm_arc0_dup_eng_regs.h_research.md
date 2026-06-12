# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_arc0_dup_eng_regs.h

## Purpose
This auto-generated header is a pure MMIO register map for the `ARC_FARM_ARC0_DUP_ENG` block in Gaudi2. It enumerates the duplicated-engine routing table used by ARC farm firmware or driver-side bring-up code to describe where TPC, MME, NIC, EDMA, PDMA, ROT, and reserved engine endpoints live, plus the per-context ARC context ID and ARC CID offset arrays.

## Important APIs/data structures
- `mmARC_FARM_ARC0_DUP_ENG_DUP_TPC_ENG_ADDR_*`: 25 TPC engine address slots.
- `mmARC_FARM_ARC0_DUP_ENG_DUP_MME_ENG_ADDR_*`: 4 MME engine address slots.
- `mmARC_FARM_ARC0_DUP_ENG_DUP_NIC_ENG_ADDR_*`: 24 NIC engine address slots.
- `mmARC_FARM_ARC0_DUP_ENG_DUP_EDMA_ENG_ADDR_*`: 8 EDMA engine address slots.
- `mmARC_FARM_ARC0_DUP_ENG_DUP_PDMA_ENG_ADDR_*`, `...ROT...`, `...RSVD...`: smaller endpoint groups.
- `mmARC_FARM_ARC0_DUP_ENG_DUP_*_ENG_MASK*`: enable/mask registers for each duplicated engine family.
- `mmARC_FARM_ARC0_DUP_ENG_DUP_TRANS_DATA_Q_*`: translation queue payload slots, grouped by queue index.
- `mmARC_FARM_ARC0_DUP_ENG_DUP_GENERAL_CFG`, `...DUP_BP_CFG`: top-level duplication policy and backpressure control.
- `mmARC_FARM_ARC0_DUP_ENG_DUP_GRP_ENG_ADDR_OFFSET_*`: per-group address offsets.
- `mmARC_FARM_ARC0_DUP_ENG_DUP_DBG_*`: in-group translation and output request telemetry.
- `mmARC_FARM_ARC0_DUP_ENG_ARC_CONTEXT_ID_*` and `...ARC_CID_OFFSET_*`: 64-entry per-context metadata tables.

## Control flow
There is no executable logic in the header. Runtime code is expected to:
1. Program engine address arrays for each duplicated engine family.
2. Apply masks and global configuration to select active routes.
3. Optionally inspect debug counters and translation queues when duplication behavior is wrong.
4. Use the 64-entry context-ID and CID-offset tables to bind ARC contexts to duplicated engine addressing rules.

## Dependencies
- Depends only on the preprocessor and inclusion by C code that performs MMIO reads/writes.
- Implicitly pairs with low-level helpers such as `readl()`/`writel()` and base-address definitions elsewhere in the habanalabs Gaudi2 driver.
- No companion mask header is listed here, so bit-level semantics for non-array registers must come from other generated headers or integration code.

## Integration points
- ARC farm initialization code that discovers or programs per-engine duplicated address windows.
- Firmware loading or scheduler code that assigns ARC contexts to hardware engines.
- Debug tooling that dumps translation queues, group offsets, and context mappings.

## Risks
- The header is index-heavy and repetitive; off-by-one use of array-like macros is an obvious integration hazard.
- Register names encode semantics but not field definitions, so callers can misprogram `GENERAL_CFG`/`BP_CFG` without the matching bit descriptions.
- Because the file is auto-generated, local edits would be overwritten and are the wrong place for fixes.

## Test/build signals
- Build signal: successful compile proves only that the macros resolve; it does not validate address correctness.
- Runtime signal: duplication setup should be validated by register-dump tests or bring-up logs that confirm expected engine address tables, context IDs, and debug status values.
- Absence of inline logic means unit tests must exist in higher-level code that consumes these register offsets.
