# Research: sources/linux/arch/powerpc/include/asm/plpar_wrappers.h

## Purpose
Provides inline wrappers around pSeries hypervisor (`plpar`) calls for CPU yielding, VPA/DTL registration, PTE/HPT management, TCE operations, guest creation/run state, and assorted privileged controls.

## Important APIs/data structures
- CPU scheduling helpers `poll_pending()`, `cede_processor()`, `vpa_call()`, and VPA/SLB-shadow/DTL register/unregister wrappers.
- HPT/PTE helpers `plpar_pte_enter()`, `plpar_pte_remove*()`, `plpar_pte_read*()`, `plpar_pte_protect()`, and HPT resize wrappers.
- IOMMU/TCE helpers `plpar_tce_get()`, `plpar_tce_put*()`, and `plpar_tce_stuff()`.
- Guest/ultravisor-related helpers `plpar_guest_create*()`, `plpar_guest_set_state()`, `plpar_guest_run_vcpu()`, `plpar_guest_get_capabilities()`, and `pseries_rpt_invalidate()`.

## Control flow
Each inline wrapper marshals arguments into the corresponding hypervisor call ABI, often selecting alternate stubbed behavior under configuration guards. Many paths simply package registers and forward to lower-level `plpar_hcall*` primitives.

## Dependencies
Includes string, irqflags, delay helpers, and PowerPC hypervisor/PACA/LPPACA/page definitions.

## Integration points
Used widely by pSeries CPU management, hashed-page-table management, IOMMU/TCE setup, and nested/secure guest support.

## Risks
These wrappers are thin but high-impact. Argument ordering, endianness, and configuration-dependent stubs must match hypervisor ABI exactly.

## Test/build signals
Signals include pSeries builds and runtime coverage of VPA registration, HPT/PTE manipulation, CPU cede/prod paths, and guest-management hypercalls.
