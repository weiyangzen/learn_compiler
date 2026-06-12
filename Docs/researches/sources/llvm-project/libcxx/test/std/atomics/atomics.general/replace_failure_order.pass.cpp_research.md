# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.general/replace_failure_order.pass.cpp

## Purpose
This libc++ atomics test checks that compare-exchange overloads using a single `memory_order` argument correctly replace forbidden failure orders before reaching compiler atomic intrinsics.

## Important APIs/Data Structures
- `std::atomic<int>` is the concrete atomic type used for compare-exchange coverage.
- The relevant API contract is the one-argument compare-exchange rule that maps `release` failure order to `relaxed` and `acq_rel` failure order to `acquire`.
- Commented standard notes in the file describe the [atomics.types.operations.req] failure-order replacement requirement.

## Control Flow
- `main` creates `std::atomic<int>` objects and performs compare-exchange operations using orders such as `memory_order_release` and `memory_order_acq_rel`; the important signal is that the calls compile and run.
- The source intentionally keeps the object model simple so the signal is about memory-order lowering rather than value-type behavior.

## Dependencies
- Standard headers used here: atomic.
- Test support dependency: test_macros.h.

## Integration Points
- Integrates with libc++ atomics general tests and protects compare-exchange wrappers around compiler builtins.
- The codegen variant also integrates with lit `RUN:` commands, Clang, TSAN feature detection, and textual inspection of emitted LLVM IR.
- This is a regression guard for implementations where the frontend or sanitizer runtime expects valid success/failure order pairs.

## Risks
- The runtime test has limited visibility into the lowered failure order; it primarily catches implementations that fail to lower accepted source orders at all.
- Changes in compiler builtin semantics or TSAN instrumentation may require coordinated updates to this test.

## Test/Build Signals
- Runtime libc++ lit test: success is normal compilation and process exit after all assertions pass.
- No explicit lit UNSUPPORTED/XFAIL/REQUIRES metadata appears in this file.
