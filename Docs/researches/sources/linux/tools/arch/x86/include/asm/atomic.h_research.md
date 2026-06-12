# Research: sources/linux/tools/arch/x86/include/asm/atomic.h

## Purpose
This tools header implements a small x86 atomic API needed by Linux tools code, using locked instructions and cmpxchg helpers.

## Important APIs/Data Structures
- `LOCK_PREFIX` is the `lock;` instruction prefix string.
- `ATOMIC_INIT(i)` initializes an `atomic_t`.
- `atomic_read()` uses `READ_ONCE` on `counter`.
- `atomic_set()` assigns the counter directly.
- `atomic_inc()` emits locked `incl`.
- `atomic_dec_and_test()` uses `GEN_UNARY_RMWcc` with locked `decl` and condition code `e`.
- `atomic_cmpxchg()` wraps `cmpxchg()`.
- `test_and_set_bit()` and `test_and_clear_bit()` use locked `bts` and `btc` via `GEN_BINARY_RMWcc`.

## Control Flow
Inline functions execute one atomic instruction or helper macro per call. The read and set helpers are simple memory accesses with compiler semantics; mutation helpers rely on x86 locked read-modify-write operations.

## Dependencies
It includes `linux/compiler.h`, `linux/types.h`, local `rmwcc.h`, `asm/asm.h`, and `asm/cmpxchg.h`. It requires `atomic_t` to provide a `counter` member.

## Integration Points
Perf and other tools code use this as the x86 backend for common atomic operations.

## Risks
`atomic_set()` is a plain store and does not imply full ordering. The `GEN_*_RMWcc` macros must return condition-code results correctly, or decrement/test and bit operations will be wrong. Instruction size selection for bit ops comes from `__ASM_SIZE`.

## Test/Build Signals
Successful x86 tools builds plus unit tests or stress tests for increment, decrement-to-zero, cmpxchg, and bit test/set/clear are the expected signals.
