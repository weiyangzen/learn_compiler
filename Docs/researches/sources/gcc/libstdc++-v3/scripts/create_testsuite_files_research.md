# Research: sources/gcc/libstdc++-v3/scripts/create_testsuite_files

## Purpose
Builds the testsuite manifest files that partition libstdc++ tests into normal, interactive, performance, and SIMD buckets.

## Important APIs/Data Structures
- Inputs: `srcdir` and `outdir`.
- Output manifests: `testsuite_files`, `testsuite_files_interactive`, `testsuite_files_performance`, and `testsuite_files_simd`.
- Temporary files under `${TMPDIR:-/tmp}/ctt$$.*`.
- Directory list `dlist` covering the testsuite categories to scan.

## Control Flow
The script enters the testsuite source directory, enumerates `.cc` and `.c` files under the configured directory list, sorts the combined list, and then applies successive grep-based filters. Files matching `_xin` are split into the interactive manifest, files under `performance` go to the performance manifest, files under `simd/tests/` go to the SIMD manifest, and the remaining entries become the default `testsuite_files` list.

## Dependencies
Depends on `find`, `sort`, `grep`, `cp`, `rm`, and a testsuite directory layout consistent with the hardcoded `dlist`.

## Integration Points
The manifests produced here are consumed by scripts such as `check_compile`, `check_performance`, and SIMD-related test machinery. The comments explicitly align directory choices with `libstdc++-dg/conformance.exp`.

## Risks
The partitioning logic is filename-pattern-based and order-sensitive, so a misplaced test path or new category can route tests into the wrong manifest. Temporary-file cleanup is straightforward but not trap-protected, so interruptions can leave residue.

## Test/Build Signals
Success is indicated by non-empty manifest files written to the output directory. The explicit split into interactive, performance, SIMD, and normal lists documents the expected downstream test execution modes.
