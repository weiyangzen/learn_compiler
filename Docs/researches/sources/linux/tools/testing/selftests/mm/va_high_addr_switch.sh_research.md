# Research: sources/linux/tools/testing/selftests/mm/va_high_addr_switch.sh

## Purpose
`va_high_addr_switch.sh` is the shell harness for the high-address mmap switch test. It checks architecture prerequisites, config support, CPU support, and hugepage availability, then runs `va_high_addr_switch --run-hugetlb`.

## Important APIs/Data Structures
- Uses `ksft_skip=4` for kselftest skip status.
- Tracks `orig_nr_hugepages` so `/proc/sys/vm/nr_hugepages` can be restored.
- Defines helper functions for x86_64 checks, powerpc64 checks, hugepage save/restore/setup, and skip handling.

## Control Flow
- `check_test_requirements()` dispatches by `uname -m`; x86_64 requires at least five page-table levels and `la57`, powerpc64 requires five levels, radix MMU, and hugepages.
- The script saves current hugepage count, ensures six hugepages are available, runs `./va_high_addr_switch --run-hugetlb`, restores the original hugepage count, and exits with the binary status.

## Dependencies
- Reads `/proc/config.gz` or `/boot/config-$(uname -r)`, `/proc/cpuinfo`, `/proc/meminfo`, and `/proc/sys/vm/nr_hugepages`.
- Requires `gzip`, `grep`, `awk`, and write access to hugepage sysctl for setup.
- Depends on the sibling `va_high_addr_switch` binary.

## Integration Points
- Intended as the kselftest `TEST_PROGS` style wrapper for the C binary when hugetlb coverage is required.
- Complements `va_high_addr_switch.c` by handling environment checks that are more convenient in shell.

## Risks
- If interrupted between setup and restore, hugepage count may remain modified.
- Config parsing assumes `PGTABLE_LEVELS` is present and numeric.
- Root or sufficient privilege is needed to adjust hugepages.

## Test/Build Signals
- Emits skip messages with status 4 when prerequisites are absent.
- Pass/fail status is exactly the wrapped binary's exit code after restoration.
