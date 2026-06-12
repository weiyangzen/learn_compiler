# Research: sources/linux/tools/testing/selftests/arm64/mte/check_ksm_options.c

## Purpose
Tests that MTE-tagged pages interact correctly with Kernel Samepage Merging, specifically that tagged pages should not be merged despite identical contents.

## Important APIs/Data Structures
Uses KSM sysfs paths under `PATH_KSM` and stores prior settings in `ksm_sysfs[5]`. Helpers `read_sysfs()`, `write_sysfs()`, `mte_ksm_setup()`, `mte_ksm_restore()`, `mte_ksm_scan()`, and `check_madvise_options()` manage KSM state and test pages.

## Control Flow
`main()` runs MTE setup, records page size, installs SIGBUS/SIGSEGV handlers, sets a four-test plan, enables/tunes KSM, and evaluates private/shared mmap mappings under sync and async modes. Each test allocates tagged memory, fills identical data, marks it `MADV_MERGEABLE`, waits for at least one KSM scan, and passes if KSM did not merge the tagged pages. It then restores KSM and MTE state.

## Dependencies
Depends on `/sys/kernel/mm/ksm/`, permissions to write KSM sysfs knobs, MTE helper allocation, `madvise(MADV_MERGEABLE)`, and kselftest.

## Integration Points
Provides MTE coverage for memory-management interaction with KSM rather than direct tag fault behavior.

## Risks
The setup line for `max_page_sharing` writes `ksm_sysfs[3] + TEST_UNIT` immediately after reading into `ksm_sysfs[2]`, leaving `ksm_sysfs[3]` at its zero-initialized value until later; this is a likely bug or typo. KSM scanning is timing-sensitive and bounded by `MAX_LOOP`. Global KSM settings are modified and must be restored.

## Test/Build Signals
Reports four kselftest cases. Missing KSM support currently returns failure from the individual check rather than a top-level skip.
