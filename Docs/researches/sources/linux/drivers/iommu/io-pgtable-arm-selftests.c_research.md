# Research: sources/linux/drivers/iommu/io-pgtable-arm-selftests.c

## Purpose
Defines KUnit selftests for the ARM LPAE io-pgtable allocator, validating map, overlap rejection, translation lookup, unmap, remap, and boundary cases across page-size and address-size combinations.

## Important APIs/Data Structures
Main test functions are `arm_lpae_run_tests()` and `arm_lpae_do_selftests()`. Registers `io_pgtable_arm_test` with KUnit. Uses dummy `iommu_flush_ops` callbacks and `struct io_pgtable_cfg`.

## Control Flow
The KUnit test creates a dummy device, iterates supported page-size sets and IAS/OAS pairs, allocates both ARM_64_LPAE_S1 and S2 tables, checks empty translations, maps each supported granule, verifies overlap rejection, checks `iova_to_phys`, fully unmaps, remaps write-only blocks, and tests the last largest page of the input address space.

## Dependencies
Depends on KUnit, KUnit device helpers, generic `io-pgtable` APIs, ARM LPAE constants from `io-pgtable-arm.h`, and working LPAE backend registration in `io-pgtable.c`.

## Integration Points
Exercises the public io-pgtable ops used by ARM SMMU-style drivers without requiring real IOMMU hardware.

## Risks
Tests assume coherent walks and dummy TLB operations, so they do not cover DMA sync/incoherent walker paths. The typo "concatednated" is harmless. Early returns before `free_io_pgtable_ops()` on failure can intentionally stop the test but may leave allocations for the failing case.

## Test/Build Signals
Builds as a KUnit suite with module description/license. Runtime signal is KUnit output for `io-pgtable-arm-test` with pass/fail counts logged by the test.
