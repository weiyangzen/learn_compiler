# Research: sources/gcc/libstdc++-v3/testsuite/Makefile.am

## Purpose
- Hand-maintained Automake source for the libstdc++ testsuite driver. It defines how test file lists are generated, how `site.exp` is produced, and which specialized test modes exist.

## Important APIs/Data Structures
- Key variables include `lists_of_files`, `RUNTESTDEFAULTFLAGS`, `EXPECT`, `check_p_subdirs`, `debug_flags`, `parallel_flags`, and `CLEANFILES`.
- Major targets: `site.exp`, `baseline_symbols`, `new-abi-baseline`, `check-DEJAGNU`, `check-abi`, `check-compile`, `check-performance`, `check-simd`, `check-debug`, `check-parallel`, and `clean-local`.

## Control Flow
- Generates `testsuite_files*` lists by calling `scripts/create_testsuite_files`.
- Rebuilds `site.exp` with configure-time variables plus preserved local overrides.
- Runs DejaGnu normally or in parallel by synthesizing numbered subdirectories and merging `*.sum`/`*.log` output.
- Provides specialized entry points for ABI baseline generation, compile-only sweeps, performance tests, SIMD tests, debug mode, and parallel mode.

## Dependencies
- Includes `$(top_srcdir)/fragment.am` and relies on configure substitutions such as `$(glibcxx_srcdir)`, `$(glibcxx_builddir)`, compiler tools, and DejaGnu variables.
- Invokes helper scripts like `create_testsuite_files`, `extract_symvers`, `check_compile`, `check_performance`, `check_simd`, and `dg-extract-results.sh`.

## Integration Points
- Central build-system entry point for nearly every libstdc++ testsuite run mode.
- Couples Automake-generated infrastructure with DejaGnu expectations and symbol-baseline maintenance for ABI checks.

## Risks
- High integration surface: incorrect path substitution or shell quoting can break broad portions of the testsuite.
- Parallel result merging and `site.exp` regeneration are fragile areas because they coordinate generated directories and preserved local overrides.
- Variables like `performance_script` vs. `check_performance_script` must stay aligned with surrounding build machinery.

## Test/Build Signals
- The file itself is the build signal source: it declares run modes and cleanup policy.
- Presence of ABI baseline and DejaGnu targets shows this directory is the orchestration layer rather than a single test case.
