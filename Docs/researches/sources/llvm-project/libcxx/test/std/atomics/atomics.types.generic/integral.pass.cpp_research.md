# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.types.generic/integral.pass.cpp

## Purpose
This libc++ generic atomics test checks integral `std::atomic` specializations across load/store, exchange, compare-exchange, arithmetic, bitwise fetch operations, and typedef behavior.

## Important APIs/Data Structures
- Primary API: integral `std::atomic<T>` specializations.
- The file uses `<atomic>` specializations, type traits, and direct assertions to encode the standard contract under test.
- Commented synopsis entries in the source include: struct atomic<integral>, bool is_lock_free() const volatile;, bool is_lock_free() const;, void store(integral desr, memory_order m = memory_order_seq_cst) volatile;, void store(integral desr, memory_order m = memory_order_seq_cst);, integral load(memory_order m = memory_order_seq_cst) const volatile;, integral load(memory_order m = memory_order_seq_cst) const;, operator integral() const volatile;.
- Custom structs or helper templates are local to the file when needed for layout, throwing, or non-power-of-two-size coverage.

## Control Flow
- `main` performs direct runtime operation sequences on volatile and non-volatile atomic objects and checks each result with `assert`.

## Dependencies
- Standard headers used here: atomic, cassert, cstdint, new, cmpxchg_loop.h.
- Test support dependencies: test_macros.h.

## Integration Points
- Runs under libc++ `test/std/atomics/atomics.types.generic`.
- Complements the `atomic_ref`, flag, fence, and floating-point specialization tests by covering the primary `std::atomic<T>` template and standard typedefs.
- Platform and language-mode lit metadata control when target-specific atomic support is expected.

## Risks
- Generic atomic behavior is target-sensitive for lock-free queries, object size, alignment, and compiler builtin support.

## Test/Build Signals
- Runtime libc++ lit test: success is normal compilation and process exit after all assertions pass.
- Lit metadata in this file: XFAIL: !has-64-bit-atomics.
