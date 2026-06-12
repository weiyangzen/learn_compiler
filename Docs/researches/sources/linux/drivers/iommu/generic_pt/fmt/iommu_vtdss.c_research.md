# Research: sources/linux/drivers/iommu/generic_pt/fmt/iommu_vtdss.c

## Purpose
This source instantiates the generic IOMMU page-table implementation for Intel VT-d second-stage page tables.

## Important APIs/Data Structures
It defines `PT_FMT vtdss` and supported features for range flushing, forced coherence, forced writable mappings, and DMA-incoherent page-table memory. The generated public functions come from the generic template and are namespaced with the `vtdss_` prefix.

## Control Flow
The file delegates all compile-time and runtime behavior to `iommu_template.h`, which includes `vtdss.h`, the generic common contract, and production or KUnit implementation code.

## Dependencies
It depends on the VT-d second-stage format header supporting dirty tracking, software bits, DMA-incoherent flushing, and forced-writable behavior. It also depends on Kconfig excluding `GENERIC_ATOMIC64`.

## Integration Points
Intel IOMMU Kconfig selects `IOMMU_PT_VTDSS`. The generated hardware-info function provides second-stage root pointer and address-width encoding used by VT-d nested/scalable-mode code.

## Risks
Forced writable behavior exists for a hardware erratum and rejects read-only mappings in affected nested-parent domains. DMA-incoherent support requires correct driver-provided IOMMU device and software-bit synchronization.

## Test/Build Signals
Build signal is `CONFIG_IOMMU_PT_VTDSS`. KUnit covers 3-, 4-, and 5-level topologies and the format feature set through test recompilation.
