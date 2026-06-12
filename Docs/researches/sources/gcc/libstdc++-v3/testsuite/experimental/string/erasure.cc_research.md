# Research: sources/gcc/libstdc++-v3/testsuite/experimental/string/erasure.cc

## Purpose
- Behavioral regression for the experimental string erasure helpers `erase` and `erase_if`.

## Important APIs/Data Structures
- The free algorithms `std::experimental::erase` and `std::experimental::erase_if` are the entire API surface under test.
- The file uses concrete `std::string` values as the observable data structure, so regression signals come from mutated string contents rather than abstract iterators.

## Control Flow
- `main()` calls `test01` and `test02`, each of which mutates a concrete string and immediately checks the resulting contents.
- There is no data-driven harness here; the control flow is intentionally tiny because the test is pinning one algorithmic behavior regression.

## Dependencies
- The file directly includes `<experimental/string>`, `<testsuite_hooks.h>`.
- `<testsuite_hooks.h>` provides the conventional libstdc++ testsuite `VERIFY` macro used by the non-SIMD files in this subset.
- Embedded DejaGnu directives constrain how the testsuite drives this file: do run { target c++14 .

## Integration Points
- The file connects the experimental free erasure helpers to ordinary string mutation semantics, effectively checking that the helper API composes correctly with standard string storage.

## Risks
- The main risk is specification drift: this file encodes exact behavior for one narrow API surface, so subtle implementation changes can break it before broader smoke tests notice.

## Test/Build Signals
- Embedded DejaGnu directives show the intended build/run mode: do run { target c++14 .
- The file contains 3 visible assertion-style checks/macros, which is a useful proxy for whether it is runtime-heavy, compile-only, or mostly a helper header.
