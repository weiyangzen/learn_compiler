# Research: sources/linux/tools/testing/selftests/mm/run_vmtests.sh

## Purpose
This shell script is the top-level orchestrator for Linux mm selftests. It selects categories, prepares huge pages and temporary resources, runs binaries/wrappers with TAP-compatible output, summarizes pass/skip/fail counts, and restores global knobs it changes.

## Important APIs/data structures
Key state includes `VM_SELFTEST_ITEMS`, `RUN_ALL`, `RUN_DESTRUCTIVE`, `TAP_PREFIX`, counters for total/pass/fail/skip, `HAVE_HUGEPAGES`, hugepage counts, architecture detection, and optional XFS mount variables. Core functions are `usage()`, `test_selected()`, `run_gup_matrix()`, `tap_prefix()`, `tap_output()`, `pretty_name()`, and `run_test()`.

## Control flow
The script parses `-a`, `-t`, `-n`, and `-d`, computes hugepage requirements from `/proc/meminfo`, tries to provision huge pages, then runs categories in a fixed order. `run_test()` filters by category, performs hugepage cleanup/compaction for THP and hugetlb tests, executes the command, translates return code 4 to skip, emits TAP lines, and updates counters. Near the end it creates an optional loop-mounted XFS filesystem for `split_huge_page_test`, unloads optional hwpoison modules if loaded, restores hugepage counts, prints a summary, and exits with the aggregate status.

## Dependencies
It depends on bash, root access for many sysctl/sysfs writes, built selftest binaries in the current directory, `sudo`, `modprobe`, `mkfs.xfs`, `mount`, `truncate`, `/proc`, `/sys/kernel/mm/hugepages`, and optional kernel modules such as `hwpoison_inject`. Wrapper scripts such as `test_vmalloc.sh`, `test_hmm.sh`, and `test_page_frag.sh` are invoked as category members.

## Integration points
This is the CI/user entry point for the mm selftest directory. It maps human categories like `pagemap`, `pfnmap`, `process_madv`, `thp`, `page_frag`, and `rmap` to concrete binaries and scripts, making it the glue between individual tests and kselftest automation.

## Risks
The script mutates system-wide settings including hugepage counts, drop caches, compaction, shm limits, Yama ptrace scope, XFS loop mounts, and optional soft-offline settings for destructive tests. Interrupted runs may leave mounted filesystems or altered sysctls. Category filtering is string-based, so category naming must stay aligned with the usage list and wrapper expectations.

## Test/build signals
A successful run prints TAP version/output unless disabled, per-test `[PASS]`/`[SKIP]`/`[FAIL]`, a final `SUMMARY: PASS=... SKIP=... FAIL=...`, and a TAP plan. Exit code is 0 for all pass, 4 if any skip without failure, and 1 on failure. Missing privileges or resources commonly produce skips before individual tests execute.
