# Research: sources/linux/drivers/iommu/generic_pt/kunit_iommu.h

## Purpose
This header provides the shared KUnit fixture and helper definitions used by generic IOMMU page-table tests.

## Important APIs/Data Structures
`struct kunit_iommu_priv` combines an `iommu_domain`, `pt_iommu_table`, dummy device, top lock, configuration, page-size metadata, and test output-address values. It defines test domain ops through `kunit_pt_ops`, fake driver callbacks `pt_kunit_change_top()` and `pt_kunit_get_top_lock()`, and helper macros for errno assertions and parameterized format configs.

## Control Flow
`pt_kunit_priv_init()` registers a dummy KUnit device, initializes a top lock, selects a format config, fills default hardware limits, initializes `pt_iommu`, retrieves page-size information, and computes safe test ranges. KUnit parameter generation iterates over format-supplied `kunit_fmt_cfgs`.

## Dependencies
It depends on KUnit device/test APIs, `iommu-pages.h`, `pt_iter.h`, generic IOMMU declarations, and format-generated `pt_iommu_<fmt>_init()`. It also accounts for 32-bit host limitations.

## Integration Points
Both `kunit_generic_pt.h` and `kunit_iommu_pt.h` include this fixture. The dummy driver ops let generic dynamic-top code run without hardware while preserving lock/change-top call structure.

## Risks
The dummy `change_top` callback does not program hardware, so tests validate software state only. 32-bit hosts reduce coverage to avoid API type truncation and overflow.

## Test/Build Signals
Compilation with `GENERIC_PT_KUNIT=1` validates the fixture for each format. Runtime KUnit success shows that format initialization, domain ops, page-size discovery, and dummy-device allocation all work.
