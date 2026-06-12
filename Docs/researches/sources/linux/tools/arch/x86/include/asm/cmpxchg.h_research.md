# Research: sources/linux/tools/arch/x86/include/asm/cmpxchg.h

## Purpose
This tools header implements x86 compare-and-exchange helpers for 1-, 2-, 4-, and on x86_64 8-byte objects.

## Important APIs/Data Structures
- `__cmpxchg_wrong_size()` is declared with `__compiletime_error` to flag unsupported operand sizes.
- `__X86_CASE_B/W/L/Q` encode supported operand sizes; `Q` is disabled as `-1` on non-x86_64.
- `__raw_cmpxchg(ptr, old, new, size, lock)` emits size-specific `cmpxchg{b,w,l,q}` inline assembly.
- `__cmpxchg()` applies `LOCK_PREFIX`.
- `cmpxchg(ptr, old, new)` selects size from `sizeof(*(ptr))`.

## Control Flow
The macro flow evaluates typed old/new values, switches on operand size, emits the corresponding assembly, and returns the original memory value. Unsupported sizes call the error symbol.

## Dependencies
It includes `<linux/compiler.h>` and expects types `u8`, `u16`, `u32`, `u64` plus `LOCK_PREFIX` from including code such as `atomic.h`.

## Integration Points
x86 atomic operations and tools synchronization primitives use this header for compare-and-swap behavior.

## Risks
The header relies on `LOCK_PREFIX` being defined before `__cmpxchg()` is expanded. On 32-bit x86, 8-byte cmpxchg is intentionally unavailable through this macro. Incorrect type size or alignment in callers can produce compile errors or inefficient code.

## Test/Build Signals
Signals include successful atomic builds, compile-time rejection of unsupported sizes, and runtime tests where cmpxchg returns the previous value and updates memory only when it matches `old`.
