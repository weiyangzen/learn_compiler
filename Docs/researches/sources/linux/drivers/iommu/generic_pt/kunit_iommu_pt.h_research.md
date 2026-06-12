# Research: sources/linux/drivers/iommu/generic_pt/kunit_iommu_pt.h

## Purpose
This header defines KUnit tests for the generic IOMMU page-table operations produced by `iommu_pt.h`, especially map, unmap, iova-to-phys, page-size selection, table replacement, dirty tracking, and dynamic top growth.

## Important APIs/Data Structures
The tests use `iommu_map()`, `iommu_unmap()`, `iommu_iova_to_phys()`, generic walkers, `struct count_valids`, and fixture data from `struct kunit_iommu_priv`. Helpers such as `count_valids()`, `count_valids_single()`, `do_unmap()`, and `check_iova()` verify mapping state.

## Control Flow
Tests map every supported page size, inspect page-table leaves through walkers, verify translations page-by-page, unmap ranges, and ensure valid entries disappear. Other tests populate small mappings then replace lower tables with larger leaves, exercise top-level growth for dynamic formats, and validate dirty tracking when supported.

## Dependencies
It depends on `kunit_iommu.h`, `pt_iter.h`, Linux IOMMU APIs, KUnit APIs, and the format being compiled in KUnit mode. Some dirty paths depend on IOMMUFD driver/test configuration and format dirty-bit support.

## Integration Points
The Makefile builds a KUnit object for each enabled format by recompiling its `iommu_<fmt>.c`; this header is included through `iommu_template.h`. It validates the same generated domain ops real drivers consume.

## Risks
Tests must avoid host API width limits, so some high-address and large-page cases are skipped or constrained on 32-bit systems. The fixture’s fake hardware callbacks mean IOTLB/hardware programming behavior is not fully validated.

## Test/Build Signals
`CONFIG_IOMMU_PT_KUNIT_TEST` enables these tests. Passing KUnit results are strong signals for generic map/unmap correctness across enabled formats and configured page-size matrices.
