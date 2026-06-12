# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/unordered_map/debug/merge3_neg.cc

## Purpose
This file is a debug-mode negative runtime test for std::unordered_map container merge behavior. It intentionally performs an invalid operation and relies on the libstdc++ debug wrapper to detect the misuse under c++17.

## Important APIs/Data Structures
- Primary subject: `std::unordered_map` via <unordered_map>, <algorithm>, <testsuite_hooks.h>.
- Named helper aliases/types: `test_type`.
- Key APIs exercised: `count`, `find`, `merge`.

## Control Flow
- The interesting branch is the invalid operation itself: once the bad iterator/bucket/container action executes, debug-mode checking is expected to terminate or flag the program.

## Dependencies
- Direct includes: <unordered_map>, <algorithm>, <testsuite_hooks.h>.
- Testsuite helpers: `testsuite_hooks.h` for `VERIFY`.
- Harness/environment requirements: libstdc++ debug mode.

## Integration Points
- The test is integrated with GCC's `dg` harness, so pass/fail is determined by runtime success, successful compilation, preprocessing, or expected diagnostics rather than by standalone output.
- Debug-mode coverage exercises wrapper iterator bookkeeping and singularity/invalidation tracking that do not exist in release-mode containers.

## Risks
- This test can regress either by accepting a program that should be rejected or by changing the diagnostic surface enough for the expected `dg-error`/`dg-bogus` contract to stop matching.
- Debug-mode bookkeeping is a distinct code path, so iterator singularity, bucket bounds, or container ownership checks can fail here without affecting release-mode behavior.

## Test/Build Signals
- Harness mode: `run` under `c++17`.
- Relevant `dg` directives: `// { dg-do run { target c++17 xfail *-*-* } }`; `// { dg-require-debug-mode "" }`.
- Signals in the body: 4 `VERIFY`, 0 compile-time assertions, 0 expected-error markers, 0 bogus-diagnostic suppressions.
