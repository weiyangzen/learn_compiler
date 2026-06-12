# Research: sources/llvm-project/libcxx/test/std/language.support/support.dynamic/ptr.launder/launder.types.verify.cpp

## purpose
- Negative compile test for `std::launder`, ensuring cv-qualified `void*` and function-pointer arguments are rejected.

## important APIs/data structures
- Standard APIs used directly: `launder`.
- Local helper types/data structures: `T`.
- Included headers and harness files: `<new>`, `<cassert>`, `"test_macros.h"`.

## control flow
- The file intentionally forms invalid or warning-producing code and is judged by `expected-error`, `expected-warning`, or `expected-no-diagnostics` annotations.
- Runtime behavior is secondary or absent; the compiler diagnostic stream is the control-flow outcome.

## dependencies
- Direct dependencies are `<new>`, `<cassert>`, `"test_macros.h"`.
- Uses libc++ `test_macros.h` for dialect, ABI, feature, exception, or platform guards.
- Lit/test directives: `UNSUPPORTED: c++03, c++11, c++14`.

## integration points
- Integrates as a language-support conformance node in the libc++ lit test tree.

## risks
- Diagnostic wording and availability can be compiler-sensitive.
- A failed verify test may indicate either a library contract regression or a changed compiler diagnostic.

## test/build signals
- Expected signal is compiler diagnostic verification with 2 expected errors, 0 expected warnings, and 0 expected-no-diagnostics markers.
- Build matrix constraints: `UNSUPPORTED: c++03, c++11, c++14`.
