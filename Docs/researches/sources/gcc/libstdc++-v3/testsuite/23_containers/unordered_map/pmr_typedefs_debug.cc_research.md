# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/unordered_map/pmr_typedefs_debug.cc

## Purpose
This file is a compile-time regression/conformance test for std::unordered_map required typedef exposure. It checks that the library surface behaves as expected under c++17, using the testsuite harness as the pass/fail oracle.

## Important APIs/Data Structures
- Primary subject: `std::unordered_map` via <debug/unordered_map>.
- The test stays close to standard-library types and uses no substantial file-local helper types.
- The important API surface is mostly template instantiation, overload resolution, and header-level declarations.

## Control Flow
- There is no runtime path; the translation unit succeeds only if declarations, template instantiations, and overload resolution all remain valid.
- State is validated with 0 `VERIFY` checks and 1 compile-time assertion checks.

## Dependencies
- Direct includes: <debug/unordered_map>.
- The file depends on debug wrappers rather than the release container declarations.

## Integration Points
- The test is integrated with GCC's `dg` harness, so pass/fail is determined by runtime success, successful compilation, preprocessing, or expected diagnostics rather than by standalone output.
- Debug-mode coverage exercises wrapper iterator bookkeeping and singularity/invalidation tracking that do not exist in release-mode containers.

## Risks
- Debug-mode bookkeeping is a distinct code path, so iterator singularity, bucket bounds, or container ownership checks can fail here without affecting release-mode behavior.
- Compile-only coverage will not catch runtime state-management bugs if the API surface still type-checks.

## Test/Build Signals
- Harness mode: `compile` under `c++17`.
- Relevant `dg` directives: `// { dg-options "-D_GLIBCXX_DEBUG" }`; `// { dg-do compile { target c++17 } }`; `// { dg-skip-if "" { *-*-* } { "-D_GLIBCXX_PARALLEL" } }`.
- Signals in the body: 0 `VERIFY`, 1 compile-time assertions, 0 expected-error markers, 0 bogus-diagnostic suppressions.
