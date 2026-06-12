# Research: sources/linux/drivers/platform/x86/intel/pmt/discovery-kunit.c

## Purpose
`discovery-kunit.c` provides KUnit coverage for Intel PMT discovery feature lookup. It iterates known PMT feature IDs, asks the discovery layer for telemetry regions by feature, logs discovered region metadata, and asserts basic validity of returned regions.

## Important APIs/Data Structures
- `PMT_FEATURE_COUNT` is derived from `FEATURE_MAX + 1`.
- `validate_pmt_regions()` checks each `struct telemetry_region` in a returned `struct pmt_feature_group`.
- `test_intel_pmt_get_regions_by_feature()` is the single KUnit test case.
- `intel_pmt_discovery_test_suite` registers the suite named `pmt_discovery_test`.

## Control Flow
The test loops from feature ID 1 through the maximum feature ID. Invalid feature IDs are skipped. For valid IDs, it calls `intel_pmt_get_regions_by_feature()`. `-ENOENT` and other errors are logged as warnings and skipped. A NULL group is also warned and skipped. Valid groups increment `num_available`, are passed to `validate_pmt_regions()`, and are released with `intel_pmt_put_feature_group()`. If no groups were available, the test emits a warning rather than failing.

`validate_pmt_regions()` logs platform metadata, bus/device/function, GUID, address, size, and RMID count, then asserts nonnegative numeric metadata, nonzero GUID, and non-error/non-null region address.

## Dependencies
The file depends on KUnit, Intel PMT feature definitions, Intel VSEC definitions, PMT discovery exported APIs, and module infrastructure. It imports the `INTEL_PMT_DISCOVERY` namespace.

## Integration Points
The test module is built by the PMT Makefile when `CONFIG_INTEL_PMT_KUNIT_TEST` is enabled. It exercises discovery behavior that is used by PMT consumers, including telemetry region lookup by feature ID.

## Risks
The test is hardware/environment dependent: no available PMT region groups only produces a warning, so it is more of a smoke/diagnostic test than a strict regression gate. Several assertions check unsigned fields against zero, which is structurally true but documents expected sane metadata. Because it logs every region, noisy output is possible on feature-rich systems.

## Test/Build Signals
Build signal is successful `pmt-discovery-kunit.o` compilation with KUnit and PMT discovery enabled. Runtime signal is the KUnit suite `pmt_discovery_test`; failures would indicate invalid returned region metadata or bad region addresses.
