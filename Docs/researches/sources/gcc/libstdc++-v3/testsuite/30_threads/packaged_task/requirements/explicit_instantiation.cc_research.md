# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/packaged_task/requirements/explicit_instantiation.cc

## Purpose
This libstdc++ testsuite file targets `packaged_task` and checks its requirements contract. The file is mostly a compile-only conformance probe, so successful parsing and type-checking are the primary acceptance criteria.

## Important APIs/Data Structures
The most visible APIs and data structures are `packaged_task`. Helper types include `std`, typically small clocks, RAII wrappers, or probe objects used to trigger a particular library path.

## Control Flow
Control flow is intentionally minimal because this is a `compile { target c++11 }` test; construction, overload resolution, or the presence of required declarations is enough to validate the property under test.

## Dependencies
Direct dependencies are the headers `<future>`, `<testsuite_tr1.h>`. Build-time gating comes from directives such as `// { dg-require-gthreads "" }`, which tie the file to a specific language mode, thread backend, OS family, or expected diagnostic contract.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/30_threads` subtree as one narrow probe for `packaged_task`. Requirement files are low-level ABI and contract smoke tests, ensuring typedefs, layout traits, or explicit instantiations still match the standard-facing wrapper types used by downstream code.

## Risks
Requirement and native-handle tests are exposed to ABI-facing changes such as layout, alias, or native type wrapper adjustments that might compile elsewhere but still break low-level compatibility expectations.

## Test/Build Signals
DejaGNU marks this as a `compile { target c++11 }` test with target filters `c++11` and 2 directive line(s) controlling expectations. The strongest local signals are 0 compile-time assertion(s). Successful coverage therefore depends primarily on the selected standard mode, thread backend availability, and the specific synchronization or shared-state path being exercised.
