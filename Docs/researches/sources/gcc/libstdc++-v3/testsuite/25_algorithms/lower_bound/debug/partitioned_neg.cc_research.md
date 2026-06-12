# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/lower_bound/debug/partitioned_neg.cc

## Purpose
Debug-mode negative coverage for lower_bound, intentionally exercising invalid ranges, broken partitioning, or comparator preconditions so libstdc++ diagnostics trigger during compile or run.

## Important APIs/Data Structures
Algorithms under test: `lower_bound`. Local helper types: `A`. Key local test functions: `test01()`.

## Control Flow
`main()` runs the local test helpers in file order. The negative path intentionally feeds bad inputs so debug instrumentation diagnoses the violated precondition.

## Dependencies
Standard headers: `<algorithm>`. DejaGnu directives constrain execution via `dg-do run { xfail *-*-* }`, `dg-require-debug-mode ""`.

## Integration Points
Integrated into the libstdc++ runtime testsuite as a `dg-do run` case, so behavior is validated through exit status and `VERIFY` failures. It specifically targets `_GLIBCXX_DEBUG` instrumentation instead of only the release algorithm path.

## Risks
Expected-failure coverage is sensitive to whether debug precondition checks are enabled and how diagnostics are emitted on the target.

## Test/Build Signals
Primary pass signal is successful execution with no `VERIFY` failures. The source also encodes expected warnings, typically for ignored return values. The DejaGnu contract marks the case as `xfail`, documenting a known expected-failure path.
