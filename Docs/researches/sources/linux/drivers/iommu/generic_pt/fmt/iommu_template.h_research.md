# Research: sources/linux/drivers/iommu/generic_pt/fmt/iommu_template.h

## Purpose
This header is the compile-time template harness that turns a page-table format header into either production IOMMU operations or KUnit tests.

## Important APIs/Data Structures
It derives `PTPFX_RAW`, `PTPFX`, `PT_FMT_H`, and `PT_DEFS_H` from `PT_FMT` and optional `PT_FMT_VARIANT`. These macros namespace generated symbols and select the correct `defs_<format>.h` and `<format>.h` headers.

## Control Flow
The include sequence is the control flow: generic common declarations, format definitions, `pt_defs.h`, the format header, `pt_common.h`, and finally either `iommu_pt.h` for production or `kunit_generic_pt.h` and `kunit_iommu_pt.h` for test builds. `GENERIC_PT_KUNIT` chooses the last branch.

## Dependencies
Every instantiating source must define `PT_FMT`, `PT_SUPPORTED_FEATURES`, and optionally `PT_FORCE_ENABLED_FEATURES` or `PT_FMT_VARIANT`. The named format and definition headers must exist in the same directory.

## Integration Points
All `iommu_*.c` sources in `fmt/` include this header. It is the central integration point between format-specific descriptor code and shared generic IOMMU map/unmap logic.

## Risks
Macro naming is fragile: a missing or inconsistent format macro changes symbol names or include paths. The same source is used for production and tests, so conditional compilation must preserve both modes.

## Test/Build Signals
Successful compilation of every selected `iommu_<fmt>.c` proves the include contract is satisfied. KUnit builds validate the `GENERIC_PT_KUNIT` include branch.
