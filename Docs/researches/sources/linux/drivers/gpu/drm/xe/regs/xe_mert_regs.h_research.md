# Research: sources/linux/drivers/gpu/drm/xe/regs/xe_mert_regs.h

## Purpose
This header defines MERT-related LMEM and TLB invalidation/error registers, including CAT error decoding for SR-IOV or address translation faults.

## Important APIs/Data Structures
It exports `MERT_LMEM_CFG`, `MERT_TLB_CT_INTR_ERR_ID_PORT`, `MERT_TLB_INV_DESC_A`, and bit fields such as `CATERR_VFID`, `CATERR_CODES`, `MERT_TLB_INV_DESC_A_VALID`, plus error code constants `CATERR_NO_ERROR`, `CATERR_UNMAPPED_GGTT`, and `CATERR_LMTT_FAULT`.

## Control Flow
No functions are present. Fault handling code reads the error ID port, decodes the VF ID and CAT error code, and may write the invalidation descriptor valid bit.

## Dependencies
It includes `regs/xe_reg_defs.h`.

## Integration Points
The macros integrate with memory remapping, LMTT/SR-IOV address translation fault handling, and MERT TLB invalidation flows.

## Risks
Fault code values are sparse and hardware-defined; treating unknown values as known errors can misdiagnose faults. VF ID extraction must use the exact mask to avoid attributing an error to the wrong VF.

## Test/Build Signals
Build coverage is through MERT/LMTT handling code. Runtime signals are correct reporting of unmapped GGTT and LMTT fault conditions and successful MERT TLB invalidation.
