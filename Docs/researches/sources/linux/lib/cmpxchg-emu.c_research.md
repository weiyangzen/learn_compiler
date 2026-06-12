# Research: sources/linux/lib/cmpxchg-emu.c

## Purpose
`cmpxchg-emu.c` emulates an atomic one-byte compare-and-exchange using a 32-bit compare-and-exchange for architectures that lack native byte cmpxchg support.

## Important APIs and Data Structures
- Exported API: `cmpxchg_emu_u8(volatile u8 *p, uintptr_t old, uintptr_t new)`.
- Internal `union u8_32` views a 32-bit word as four bytes.

## Control Flow
The helper aligns the target pointer down to a 32-bit word, identifies the byte index, reads the current word, checks whether the selected byte matches `old`, constructs a replacement word with the new byte, instruments the atomic read/write, and loops on 32-bit `cmpxchg()` until the full word exchange succeeds or the byte no longer matches.

## Dependencies
The file depends on atomic/cmpxchg primitives, `READ_ONCE()`, data-race annotation, instrumentation hooks, type definitions, and export support.

## Integration Points
Architectures can route byte-sized cmpxchg operations to this helper while still relying on a working 32-bit cmpxchg. It supports generic atomic byte operations and synchronization primitives that require byte exchange semantics.

## Risks
- The aligned 32-bit access must be valid for the target byte; bytes near inaccessible boundaries could fault if the containing word is not accessible.
- Endianness determines which byte index in `union u8_32` maps to the target address; this relies on native memory layout.
- Contention on neighboring bytes in the same word can increase retry rates.
- Correct instrumentation is important for KCSAN and related tooling.

## Test/Build Signals
- Build on an architecture selecting byte cmpxchg emulation.
- Tests should cover all four byte offsets in a word, match and mismatch cases, concurrent updates to other bytes, and sanitizer/instrumentation builds.
