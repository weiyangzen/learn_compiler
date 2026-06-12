# Research: sources/llvm-project/libcxx/test/std/language.support/support.initlist/support.initlist.syn/specialization.verify.cpp

## purpose
- Negative compile test confirming users cannot explicitly or partially specialize `std::initializer_list` when the compiler emits that diagnostic.

## important APIs/data structures
- Standard APIs used directly: `initializer_list`.
- Local helper types/data structures: `E`, `initializer_list`, `std`.
- Included headers and harness files: `<initializer_list>`.

## control flow
- The file intentionally forms invalid or warning-producing code and is judged by `expected-error`, `expected-warning`, or `expected-no-diagnostics` annotations.
- Runtime behavior is secondary or absent; the compiler diagnostic stream is the control-flow outcome.

## dependencies
- Direct dependencies are `<initializer_list>`.
- Lit/test directives: `UNSUPPORTED: c++03`.

## integration points
- Integrates as a language-support conformance node in the libc++ lit test tree.

## risks
- Diagnostic wording and availability can be compiler-sensitive.
- A failed verify test may indicate either a library contract regression or a changed compiler diagnostic.

## test/build signals
- Expected signal is compiler diagnostic verification with 3 expected errors, 0 expected warnings, and 1 expected-no-diagnostics markers.
- Build matrix constraints: `UNSUPPORTED: c++03`.
