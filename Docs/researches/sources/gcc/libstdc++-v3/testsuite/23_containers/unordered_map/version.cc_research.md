# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/unordered_map/version.cc

## Purpose
This file is a preprocess-only conformance probe for std::unordered_map feature-test macro exposure. It validates that the relevant feature macros are exposed with the expected values when the header set is included under c++17.

## Important APIs/Data Structures
- Primary subject: `std::unordered_map` via <unordered_map>.
- The test stays close to standard-library types and uses no substantial file-local helper types.
- The important API surface is mostly template instantiation, overload resolution, and header-level declarations.

## Control Flow
- Control flow never reaches code generation: preprocessing compares macro values and stops the build with `#error` if the contract changes.

## Dependencies
- Direct includes: <unordered_map>.
- Harness/environment requirements: the `no_pch` option set.

## Integration Points
- The test is integrated with GCC's `dg` harness, so pass/fail is determined by runtime success, successful compilation, preprocessing, or expected diagnostics rather than by standalone output.
- Feature-test macros are part of the integration contract, so downstream code can gate behavior on the same library revision signal.

## Risks
- Feature-test macro drift breaks downstream configuration logic even when the runtime implementation still appears to work.

## Test/Build Signals
- Harness mode: `preprocess` under `c++17`.
- Relevant `dg` directives: `// { dg-do preprocess { target c++17 } }`; `// { dg-add-options no_pch }`.
- Signals in the body: 0 `VERIFY`, 0 compile-time assertions, 0 expected-error markers, 0 bogus-diagnostic suppressions.
