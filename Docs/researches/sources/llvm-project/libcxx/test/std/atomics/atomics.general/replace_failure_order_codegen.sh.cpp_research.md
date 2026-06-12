# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.general/replace_failure_order_codegen.sh.cpp

## Purpose
This libc++ atomics test verifies, with Clang TSAN LLVM IR output, that single-order compare-exchange calls replace an `acq_rel` failure order with `acquire` during lowering.

## Important APIs/Data Structures
- `std::atomic<int>` is the concrete atomic type used for compare-exchange coverage.
- The relevant API contract is the one-argument compare-exchange rule that maps `release` failure order to `relaxed` and `acq_rel` failure order to `acquire`.
- Commented standard notes in the file describe the [atomics.types.operations.req] failure-order replacement requirement.

## Control Flow
- Lit compiles the file to LLVM IR with `-fsanitize=thread`, then greps the generated `__tsan_atomic32_compare_exchange_val` call for the expected success and failure order constants.
- The source intentionally keeps the object model simple so the signal is about memory-order lowering rather than value-type behavior.

## Dependencies
- Standard headers used here: atomic.
- Test support dependency: none beyond the standard library and libc++ test support headers visible in the file.

## Integration Points
- Integrates with libc++ atomics general tests and protects compare-exchange wrappers around compiler builtins.
- The codegen variant also integrates with lit `RUN:` commands, Clang, TSAN feature detection, and textual inspection of emitted LLVM IR.
- This is a regression guard for implementations where the frontend or sanitizer runtime expects valid success/failure order pairs.

## Risks
- This test is Clang/TSAN/codegen-specific and intentionally mirrors the behavioral compile test; it can fail due to instrumentation spelling changes even when source semantics are correct.
- Changes in compiler builtin semantics or TSAN instrumentation may require coordinated updates to this test.

## Test/Build Signals
- Shell-style lit test: success depends on the RUN lines and their grep/codegen checks.
- Lit metadata in this file: REQUIRES: clang; REQUIRES: tsan; RUN: %{cxx} -c %s %{flags} %{compile_flags} -O2 -stdlib=libc++ -S -emit-llvm -o %t.ll; RUN: grep -E "call i32 @__tsan_atomic32_compare_exchange_val\(.*, i32 1, i32 4, i32 2\)" %t.ll.
