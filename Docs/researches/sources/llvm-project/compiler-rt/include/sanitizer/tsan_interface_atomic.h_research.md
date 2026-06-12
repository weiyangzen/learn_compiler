# Research: sources/llvm-project/compiler-rt/include/sanitizer/tsan_interface_atomic.h

## Purpose

`tsan_interface_atomic.h` declares ThreadSanitizer's ABI-level atomic operation wrappers used by instrumented code and standard library integrations.

## Important APIs/Data Structures

The file defines atomic storage typedefs `__tsan_atomic8`, `__tsan_atomic16`, `__tsan_atomic32`, `__tsan_atomic64`, and conditionally `__tsan_atomic128`. It defines ABI-stable `__tsan_memory_order` values and declares load, store, exchange, fetch arithmetic/bitwise, compare-exchange weak/strong/value, thread fence, and signal fence functions for each supported width.

## Control Flow

Instrumented atomic operations call the width-specific wrapper with the target address, value or comparison pointer, and success/failure memory-order integers. The runtime performs the underlying atomic semantics while recording synchronization behavior for TSan.

## Dependencies

The header depends on `sanitizer/common_interface_defs.h` and compiler support for `__int128` or a sufficiently new Clang version to enable 128-bit wrappers.

## Integration Points

The memory-order enum is documented as part of the ABI and synchronized with libc++ atomic usage. Compiler-generated instrumentation and sanitizer-aware C/C++ library code rely on these stable symbol names.

## Risks

Changing enum ordering or function signatures would break ABI. `__TSAN_HAS_INT128` varies by target/compiler, so callers must guard 128-bit uses. Invalid memory-order combinations are not prevented by the C signature and must be handled by callers/runtime.

## Test/Build Signals

Build signals include successful compilation on targets with and without `__int128`. Runtime tests should exercise each width and operation, verify compare-exchange updates expected values, and confirm acquire/release/seq_cst operations affect race detection as expected.
