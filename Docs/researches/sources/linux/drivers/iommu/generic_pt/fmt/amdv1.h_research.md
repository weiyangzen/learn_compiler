# Research: sources/linux/drivers/iommu/generic_pt/fmt/amdv1.h

## Purpose
This header implements the generic page-table format contract for AMD IOMMU v1 host page tables. It defines descriptor bit layout, table/leaf decoding, contiguous page-size handling, dirty tracking, encryption/coherence feature handling, and hardware-info export.

## Important APIs/Data Structures
Key functions mapped into the generic contract include `amdv1pt_table_pa()`, `amdv1pt_entry_oa()`, `amdv1pt_load_entry_raw()`, `amdv1pt_install_leaf_entry()`, `amdv1pt_install_table()`, dirty helpers, `amdv1pt_iommu_set_prot()`, `amdv1pt_iommu_fmt_init()`, and `amdv1pt_iommu_fmt_hw_info()`. Important bits include `AMDV1PT_FMT_PR`, `AMDV1PT_FMT_D`, `AMDV1PT_FMT_NEXT_LEVEL`, `AMDV1PT_FMT_OA`, `AMDV1PT_FMT_FC`, `AMDV1PT_FMT_IR`, and `AMDV1PT_FMT_IW`.

## Control Flow
The generic walker calls AMDv1 `pt_load_entry_raw()` to classify empty, table, and OA entries. Mapping installs either a single item or repeated contiguous entries with size encoded in OA bits. Table installation uses `pt_table_install64()`, setting table IR/IW and optional SME encryption bits. Initialization validates starting level, computes maximum VA/OA width, and seeds the encoded top level.

## Dependencies
It depends on `defs_amdv1.h`, `pt_defs.h`, Linux bitfield helpers, SME memory encryption helpers, and `linux/generic_pt/iommu.h`. The implementation assumes 64-bit PTEs and 4 KiB table memory except for the IOMMUFD self-test variant.

## Integration Points
`iommu_amdv1.c` instantiates this header with AMDv1 features and forced dynamic-top/encryption/coherence. `iommu_mock.c` instantiates the same format with self-test alterations. The generic `iommu_pt.h` uses the format through `pt_*` macro aliases.

## Risks
Contiguous-size encoding is nontrivial and excludes 512 GiB pages due to a hardware bug. SME bit handling must be consistent for table and non-MMIO leaf entries. Dirty tracking over contiguous entries requires scanning and clearing all constituent items.

## Test/Build Signals
KUnit configurations include a starting level matching legacy io-pgtable behavior. Build depends on `!GENERIC_ATOMIC64` for 64-bit compare-exchange support. Runtime signals include correct hardware mode/root export and map/unmap/dirty behavior under generic IOMMU tests.
