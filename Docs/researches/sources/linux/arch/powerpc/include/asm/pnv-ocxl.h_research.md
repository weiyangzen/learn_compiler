# Research: sources/linux/arch/powerpc/include/asm/pnv-ocxl.h

## Purpose
Declares the PowerNV-specific support layer for OpenCAPI/OCXL devices, including capability discovery, transport-layer configuration, XSL register mapping, SPA management, and partition-scoped TLB invalidation.

## Important APIs/data structures
The file defines transport-rate sizing constants, the ATSD register layout (`PNV_OCXL_ATSD_*` bitfields), and capability/query APIs such as `pnv_ocxl_get_actag()`, `pnv_ocxl_get_pasid_count()`, `pnv_ocxl_get_tl_cap()`, and `pnv_ocxl_set_tl_conf()`. It also declares XSL register mapping helpers, SPA lifecycle functions, LPAR mapping helpers, and `pnv_ocxl_tlb_invalidate()`.

## Control flow
An OCXL-capable driver typically discovers ACTAG/PASID and transport capabilities, optionally maps XSL control registers, configures transport rates, sets up SPA state, maps an LPAR aperture, and then performs address translation shootdowns through `pnv_ocxl_tlb_invalidate()`. Cleanup reverses those steps with unmap and release helpers.

## Dependencies
The header depends on Linux PCI types, bitfield helpers, and PowerPC bit macros available in the OCXL build environment. Implementations sit underneath PowerNV/OPAL platform code rather than generic PCI infrastructure alone.

## Integration points
This is the platform contract consumed by PowerNV OCXL drivers that need firmware-mediated discovery and address-translation control. The ATSD definitions connect directly to radix/TLB maintenance flows used when accelerators share process or partition address spaces.

## Risks
The interface mixes firmware capability queries, MMIO register mapping, and page-translation invalidation, so sequencing mistakes can leave accelerators with stale translations or invalid apertures. The ATSD bitfields encode scope, page size, and process identity, and incorrect composition can invalidate the wrong translations or too few of them.

## Test/build signals
Build signals come from OCXL-enabled PowerNV kernels compiling against PCI and bitfield infrastructure. Runtime validation requires successful capability discovery, transport programming, interrupt/register mapping, SPA setup, and observable correctness of TLB invalidations under accelerator memory activity.
