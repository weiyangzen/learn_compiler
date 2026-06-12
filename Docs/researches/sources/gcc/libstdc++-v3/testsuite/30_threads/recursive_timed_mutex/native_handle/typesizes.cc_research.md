# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/recursive_timed_mutex/native_handle/typesizes.cc

## Purpose
This libstdc++ testsuite file targets `recursive_timed_mutex` and checks its native-handle bridge. The file is a runtime probe, so success depends on observable synchronization, exception, or state-transition behavior rather than only template well-formedness.

## Important APIs/Data Structures
The most visible APIs and data structures are `recursive_timed_mutex`, `compare_type_to_native_type`. Locally defined entry points are `main`. Type aliases and typedef probes such as `std::recursive_timed_mutex` are part of the API surface being validated.

## Control Flow
Control flow is intentionally minimal because this is a `run` test; construction, overload resolution, or the presence of required declarations is enough to validate the property under test.

## Dependencies
Direct dependencies are the headers `<mutex>`, `<thread/all.h>`. `<thread/all.h>` contributes libstdc++ testsuite helpers for comparing standard synchronization wrappers to their native pthread-backed representations. Build-time gating comes from directives such as `// { dg-additional-options "-pthread" { target pthread } }`, `// { dg-require-effective-target c++11 }`, `// { dg-require-gthreads-timed "" }`, which tie the file to a specific language mode, thread backend, OS family, or expected diagnostic contract.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/30_threads` subtree as one narrow probe for `recursive_timed_mutex`. Native-handle tests bind the standard wrapper to the underlying threading runtime, so failures here usually indicate ABI or platform adaptation drift rather than pure algorithm bugs.

## Risks
Requirement and native-handle tests are exposed to ABI-facing changes such as layout, alias, or native type wrapper adjustments that might compile elsewhere but still break low-level compatibility expectations.

## Test/Build Signals
DejaGNU marks this as a `run` test with target filters `pthread` and 4 directive line(s) controlling expectations. The strongest local signals are 0 compile-time assertion(s). Successful coverage therefore depends primarily on the selected standard mode, thread backend availability, and the specific synchronization or shared-state path being exercised.
