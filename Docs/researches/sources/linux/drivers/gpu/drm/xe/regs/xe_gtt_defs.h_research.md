# Research: sources/linux/drivers/gpu/drm/xe/regs/xe_gtt_defs.h

## Purpose
This header defines GGTT and PPGTT page-table entry bit fields, address masks, PAT bits, page-size bits, and special PTE values for Xe address translation.

## Important APIs/data structures
- GGTT fields include `XELPG_GGTT_PTE_PAT0`, `XELPG_GGTT_PTE_PAT1`, `GGTT_PTE_VFID`, `GUC_GGTT_TOP`, and `XE_GGTT_PTE_DM`.
- Shared address and validity fields include `XE_PTE_ADDR_MASK` and `XE_PTE_NULL`.
- PPGTT fields include PAT bits, PDE/PDPE page-size bits, 64K/2M/1G page markers, atomic-enable, direct-memory, and large-page flags.

## Control flow
There is no executable logic. GGTT and page-table code OR these fields into PTE/PDE dwords when mapping memory and mask them back out when decoding entries.

## Dependencies
The header has no includes and uses plain integer macros.

## Integration points
Xe GGTT, VM page-table construction, display initial-plane validation, GuC GGTT range handling, and memory-manager code use these definitions for address translation entries.

## Risks
Address masks and page-size bits are hardware ABI. Incorrect PAT, direct-memory, VFID, or page-size flags can cause cache incoherency, wrong address translation, or isolation failures in SR-IOV.

## Test/build signals
Build signal is memory-management and display code compiling with these fields. Runtime signals include correct GGTT/PPGTT mappings, valid large-page behavior, successful initial-plane DM-bit validation, and no GPU page faults for mapped BOs.
