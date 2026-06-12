# Research: sources/linux/tools/testing/selftests/nolibc/run-tests.sh

## Purpose
Automates running the nolibc test suite across many architectures using prebuilt nolibc cross toolchains and either QEMU system mode or QEMU user mode.

## Important APIs/Data Structures
Important variables include `crosstool_version`, `hostarch`, `download_location`, `build_location`, `test_mode`, `werror`, `llvm`, `all_archs`, and per-run `MAKE=(make -f Makefile.nolibc ...)`. Functions include `crosstool_arch()`, `crosstool_abi()`, `download_crosstool()`, `swallow_output()`, and `test_arch()`.

## Control Flow
The script parses options with `getopt`, optionally downloads toolchains, then iterates selected architectures. For each architecture it validates the toolchain path, builds an out-of-tree kernel/test directory, runs `defconfig`, runs either `run` or `run-user`, saves `run.out.<arch>`, and prints the passed-count line from `make report`.

## Dependencies
Depends on bash, `getopt`, `curl`, `tar`, `realpath`, QEMU, the crosstool archive layout from kernel.org, and `Makefile.nolibc`. System-mode tests also depend on kernel build prerequisites.

## Integration Points
This script is a higher-level driver over `Makefile.nolibc`, adding multi-architecture iteration, toolchain acquisition, LLVM toggling, and warning-as-error policy.

## Risks
Toolchain URLs, QEMU availability, and unsupported arch/mode combinations are external failure points. `set -e` and `swallow_output()` keep logs compact but can make a failed architecture stop the full run. The script copies `run.out` from the current directory, so it assumes make writes output where expected.

## Test/Build Signals
Per-architecture output is a short status line ending in the makefile report's passed summary. Unsupported combinations print `Unsupported configuration`; missing toolchains produce an explicit path error.
