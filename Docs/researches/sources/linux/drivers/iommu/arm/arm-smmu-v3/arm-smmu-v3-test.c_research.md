# Research: sources/linux/drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3-test.c

## Purpose

This file contains KUnit tests for ARM SMMUv3 entry-writing and invalidation bookkeeping. It verifies hitless and non-hitless stream-table-entry and context-descriptor transitions, SVA descriptor release behavior, nested STE transitions, and merge/unref/purge behavior for SMMU invalidation sets.

## Important APIs/Data Structures

- `struct arm_smmu_test_writer` wraps `struct arm_smmu_entry_writer` and records sync count, invalid-entry writes, initial/target entries, and the mutable test entry.
- `test_ste_ops` and `test_cd_ops` provide writer callbacks for STE and CD tests.
- `arm_smmu_v3_test_ste_expect_transition()` and `arm_smmu_v3_test_cd_expect_transition()` run `arm_smmu_write_entry()` and assert sync count, hitless behavior, and final content.
- Helper builders create bypass, abort, CD-table, S2, S1, SVA, release-SVA, and nested STE/CD entries.
- `arm_smmu_v3_invs_test()` validates `arm_smmu_invs_alloc()`, merge, unref, and purge operations across duplicate and SSID-specific invalidations.
- `arm_smmu_v3_test_cases` registers all KUnit cases, and `arm_smmu_v3_test_suite_init()` initializes common bypass/abort STEs.

## Control Flow

Each transition test constructs an initial and target entry, copies the initial entry, invokes the common entry writer, and lets `arm_smmu_test_writer_record_syncs()` inspect intermediate states on every sync. For hitless transitions, every intermediate valid entry must match either the initial or target entry when considering currently used bits and safe-update masks. Non-hitless tests expect an invalid entry write. The test then asserts the expected number of syncs and final equality with the target.

The invalidation test builds synthetic invalidation arrays, merges and unreferences them in a fixed sequence, verifies IDs, user counts, SSIDs, and trash counts after each operation, then purges stale entries.

## Dependencies

The file depends on KUnit, `linux/io-pgtable.h`, `arm-smmu-v3.h`, and symbols exported for KUnit testing, including SMMUv3 entry builders, used-bit helpers, SVA CD construction, and invalidation set helpers. It imports the `EXPORTED_FOR_KUNIT_TESTING` namespace.

## Integration Points

The SMMUv3 Makefile builds this object under `CONFIG_ARM_SMMU_V3_KUNIT_TEST`, while Kconfig makes that depend on KUnit and SVA. The tests exercise logic implemented in the SMMUv3 core and SVA files without requiring hardware by constructing fake SMMU, master, domain, io-pgtable, and mm objects.

## Risks

The tests encode expected sync counts for specific transition algorithms, so legitimate writer changes may require synchronized test updates. Fake structures must track the fields read by production builders; missing initialization could make tests pass or fail for the wrong reason. The suite focuses on entry-writing correctness and invalidation bookkeeping, not full hardware command execution.

## Test/Build Signals

Build with `CONFIG_ARM_SMMU_V3_KUNIT_TEST` should compile the module and import KUnit testing symbols. Running the suite named `arm-smmu-v3-kunit-test` should execute STE transition tests, CD transition tests, SVA release tests, nested transition tests, and invalidation-set tests. Failures point to unexpected invalid writes, changed sync counts, unsafe intermediate entry states, or incorrect invalidation reference accounting.
