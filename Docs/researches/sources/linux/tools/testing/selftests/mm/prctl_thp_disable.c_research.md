# Research: sources/linux/tools/testing/selftests/mm/prctl_thp_disable.c

## Purpose
This harness validates `PR_GET_THP_DISABLE` and `PR_SET_THP_DISABLE` behavior for processes. It checks both complete THP disabling and the `PR_THP_DISABLE_EXCEPT_ADVISED` mode across global THP policies and fork inheritance.

## Important APIs/data structures
`enum thp_collapse_type` models no advice, `MADV_NOHUGEPAGE`, `MADV_HUGEPAGE`, and `MADV_COLLAPSE`. `test_mmap_thp()` allocates a PMD-aligned region and checks whether it became huge with `check_huge_anon()`. Two fixture families vary `enum thp_enabled` across `THP_NEVER`, `THP_MADVISE`, and `THP_ALWAYS`.

## Control flow
Fixture setup verifies THP availability, reads PMD size, sets the relevant `prctl()` mode, saves global THP settings, rewrites the tested global policy, and runs either a nofork or forked test. The test helpers assert the prctl-reported state, run all collapse modes under the process override, clear the prctl state, and rerun the matrix under global policy alone.

## Dependencies
It depends on `kselftest_harness.h`, `thp_settings.h`, `vm_util.h`, `prctl()`, `madvise()`, and THP sysfs writability. Root or sufficient permissions may be needed for global THP sysfs changes.

## Integration points
This file is an mm selftest for the process-level THP disable interface. It uses the shared THP settings helper also used by other THP selftests, and it validates kernel behavior that affects all anonymous THP collapse paths in the current process and forked descendants.

## Risks
The test mutates global THP sysfs settings and must restore them in fixture teardown. Failures or interruptions could leave policy changes behind. THP allocation can be environment-sensitive, so helper checks rely on PMD alignment and explicit `mprotect()` separation to make `/proc` accounting reliable.

## Test/build signals
Build success requires the prctl and THP helper declarations. Runtime pass signals are harness assertions for all policy variants and fork modes. Skips indicate THP unavailable, PMD size unreadable, or the requested prctl mode unsupported.
