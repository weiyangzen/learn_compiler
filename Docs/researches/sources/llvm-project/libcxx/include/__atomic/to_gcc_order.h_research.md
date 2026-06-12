# Research: sources/llvm-project/libcxx/include/__atomic/to_gcc_order.h

## Purpose

Maps libc++ `memory_order` enum values to GCC/Clang `__ATOMIC_*` integer constants used by the GCC atomic builtin backend.

## Important APIs and Data Structures

Provides `__to_gcc_order(memory_order)` and `__to_gcc_failure_order(memory_order)`. The failure-order variant maps `memory_order_release` to acquire-compatible behavior and `memory_order_acq_rel` to `__ATOMIC_ACQUIRE` for compare-exchange failure paths.

## Control Flow

Nested conditional expressions choose relaxed, acquire, release, seq_cst, acq_rel, or consume constants. The header is enabled only when all needed `__ATOMIC_*` macros are defined by the compiler.

## Dependencies

Depends on `__atomic/memory_order.h` and `<__config>`. It relies on compiler predefined constants such as `__ATOMIC_RELAXED`, `__ATOMIC_CONSUME`, `__ATOMIC_ACQUIRE`, `__ATOMIC_RELEASE`, `__ATOMIC_ACQ_REL`, and `__ATOMIC_SEQ_CST`.

## Integration Points

Used directly by `__atomic/support/gcc.h` to pass correct order arguments into `__atomic_*` builtins. It isolates GCC-specific numeric encodings from the rest of libc++.

## Risks

The mapping has conformance consequences for synchronization. Failure order handling is especially sensitive because invalid release-like failure orders must not be forwarded unchanged to compare-exchange builtins.

## Test/Build Signals

Compile tests should verify the header is available only with complete GCC atomic constants. Atomic runtime tests should cover all order values, especially compare-exchange calls using release or acq_rel as the requested failure order.
