# Research: sources/linux/arch/powerpc/platforms/powernv/ocxl.c

## Purpose
This file implements PowerNV platform services for OpenCAPI/OCXL devices. It covers link-wide actag accounting, PASID exposure, transport-layer capability negotiation, interrupt/MMIO register discovery, shared process area setup, LPAR mapping, and OCXL TLB invalidation.

## Important APIs/Data Structures
- `struct npu_link`: shared per-physical-link state tracking desired and assigned actags per function.
- `struct actag_range`: start/count pairs for assigned actag windows.
- PCI fixup `pnv_ocxl_fixup_actag()`: harvests AFU actag requests during enumeration.
- Exported helpers:
  - `pnv_ocxl_get_actag()`
  - `pnv_ocxl_get_pasid_count()`
  - `pnv_ocxl_get_tl_cap()` / `pnv_ocxl_set_tl_conf()`
  - `pnv_ocxl_get_xsl_irq()`
  - `pnv_ocxl_map_xsl_regs()` / `pnv_ocxl_unmap_xsl_regs()`
  - `pnv_ocxl_spa_setup()` / `pnv_ocxl_spa_release()` / `pnv_ocxl_spa_remove_pe_from_cache()`
  - `pnv_ocxl_map_lpar()` / `pnv_ocxl_unmap_lpar()` / `pnv_ocxl_tlb_invalidate()`
- Local parsers for DVSEC capabilities (`find_dvsec_from_pos()`, `find_dvsec_afu_ctrl()`, `get_max_afu_index()`, `get_actag_count()`).

## Control Flow
- During PCI enumeration, `pnv_ocxl_fixup_actag()` runs as a header fixup:
  - Rejects non-PowerNV or non-OCAPI PHBs.
  - Locates or allocates the shared `npu_link`.
  - Walks AFU DVSECs to total desired actags for the current PCI function.
- On first runtime request for actags, `pnv_ocxl_get_actag()` lazily calls `assign_actags()`:
  - Totals desired actags across all functions on the link.
  - Pro-rates assignments to fit the hardware maximum of 64 actags on POWER9.
  - Returns base, enabled, and supported counts for the calling function.
- `pnv_ocxl_get_pasid_count()` currently grants the full PASID range only to the active AFU-carrying function and rejects others.
- `pnv_ocxl_get_tl_cap()` returns hard-coded POWER9 receive-template capability/rate information; `pnv_ocxl_set_tl_conf()` forwards the chosen configuration to OPAL.
- Register and interrupt helpers read OPAL-provided device-tree properties, then `ioremap()` the exposed translation/MMIO registers.
- SPA and LPAR helpers bind device state to OPAL PHB IDs and BDFNs, invoking OPAL setup/clear/map calls and returning platform-private handles or mapped MMIO windows.
- `pnv_ocxl_tlb_invalidate()` writes ATSD MMIO registers and polls completion with a timeout.

## Dependencies
- PowerNV PCI controller/PHB metadata, OPAL NPU calls, PCI extended capability parsing, and OCXL config definitions.
- Device-tree properties such as `ibm,opal-xsl-irq`, `ibm,opal-xsl-mmio`, and `ibm,mmio-atsd`.
- Standard Linux list/mutex, MMIO, and jiffies timeout utilities.

## Integration Points
- Exported symbols are consumed by higher-level OCXL driver code outside this file.
- The PCI fixup ties enumeration-time config parsing to later runtime resource allocation.
- OPAL is the control plane for TL configuration, SPA setup, LPAR mapping, and cache invalidation support.

## Risks
- Several behaviors are hard-coded to POWER9-era hardware constraints, especially actag and template assumptions.
- The file assumes device-tree properties are correct and complete; missing properties are reported as runtime failures.
- Link-wide actag assignment is shared mutable state, so consistency depends on enumeration having observed all relevant functions.
- TLB invalidation is polling-based and can time out if hardware or MMIO access stalls.

## Test/Build Signals
- Built only when `CONFIG_OCXL_BASE` selects `ocxl.o`.
- The actag aggregation path is exercised implicitly during PCI enumeration because of `DECLARE_PCI_FIXUP_HEADER`.
- Runtime validation comes from successful exported API use by OCXL drivers and from absence of OPAL/MMIO mapping errors.

