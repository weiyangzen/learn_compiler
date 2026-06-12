# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/tests/hcmd.c

## Purpose
`hcmd.c` contains a KUnit test suite that validates MVM firmware host-command name tables are sorted by command ID. Sorted tables are important for lookup correctness and predictable diagnostics.

## Important APIs/data structures
- `test_hcmd_names_sorted()` is the single KUnit test case.
- It iterates `iwl_mvm_groups` and `iwl_mvm_groups_size`, both imported from MVM code under the `EXPORTED_FOR_KUNIT_TESTING` namespace.
- Each table entry is a `struct iwl_hcmd_arr` with an `arr` pointer and `size`, and each element has a `cmd_id`.
- `KUNIT_EXPECT_LE()` asserts adjacent command IDs are nondecreasing.
- `kunit_test_suite(hcmd_names)` registers the suite named `iwlmvm-hcmd-names`.

## Control flow
- The test loops over all MVM command groups.
- Empty command arrays are skipped.
- For every populated array, adjacent elements are compared from index `0` through `size - 2`.
- Any descending pair records a KUnit expectation failure while allowing the test to continue and report all ordering issues.

## Dependencies
- Includes `<kunit/test.h>`, `<iwl-trans.h>`, and `../mvm.h`.
- Requires the MVM command name tables to be built with KUnit-visible exports.
- Depends on module namespace import `EXPORTED_FOR_KUNIT_TESTING`.

## Integration points
- Built by `mvm/tests/Makefile` into the `iwlmvm-tests` KUnit module.
- Protects host-command-name lookup tables that are used by MVM logging/debug infrastructure outside this test file.

## Risks
- The test validates ordering only, not completeness, duplicate IDs, correct names, or group membership.
- If command tables are conditionally compiled differently across configs, coverage depends on the active build configuration.
- A null `arr` is accepted and skipped, so missing tables may not be detected by this suite.

## Test/build signals
- With `CONFIG_IWLWIFI_KUNIT_TESTS` enabled, the KUnit suite `iwlmvm-hcmd-names` should appear and pass.
- A failure points to at least one adjacent command ID ordering violation in an MVM host-command table.
