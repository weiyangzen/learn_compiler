# Research: sources/linux/drivers/iommu/intel/pasid.h

## Purpose
Defines Intel VT-d PASID table layout constants, data structures, bitfield helpers, and prototypes used by PASID table management and scalable-mode domain programming.

## Important APIs/Data Structures
Defines `PASID_MAX`, `PASID_PDE_SHIFT`, `PASID_TBL_ENTRIES`, `PASID_FLAG_*`, `struct pasid_dir_entry`, `struct pasid_entry`, and `struct pasid_table`. Inline accessors handle present/FPD/PGTT extraction and set fields such as DID, SLPTR, AW, PGTT, SSADE, SRE, WPE, P, PGSNP, FLPTR, FLPM, and EAFE.

## Control Flow
The header has no standalone runtime flow, but its helpers define PASID entry mutation order. `pasid_set_present()` issues `dma_wmb()` before setting P, while `pasid_clear_present()` clears P then issues `dma_wmb()` to support hardware/software ownership transitions.

## Dependencies
Depends on kernel bit macros, VT-d page masks, `READ_ONCE`/`WRITE_ONCE`, DMA barriers, and declarations for `struct intel_iommu`, `struct dmar_domain`, and `struct device` from surrounding Intel IOMMU headers.

## Integration Points
Included by `pasid.c`, `nested.c`, `svm.c`, and `prq.c`. The prototypes form the contract between PASID programming and SVA/nested/domain attach paths.

## Risks
Bit positions are hardware ABI and errors can silently corrupt translations. Flag overlap exists by design or accident: `PASID_FLAG_NESTED` and `PASID_FLAG_FL5LP` both use `BIT(1)` in this subset. The file also contains an apparent stray `}` after `pasid_set_sre()`, which would break compilation if present in the actual build input.

## Test/Build Signals
Header correctness is exercised by compiling Intel IOMMU scalable-mode code and by runtime PASID setup for first-level, second-level, pass-through, nested, and dirty-tracking entries.
