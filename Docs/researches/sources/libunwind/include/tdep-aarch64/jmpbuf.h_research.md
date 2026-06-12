# Research: sources/libunwind/include/tdep-aarch64/jmpbuf.h

## Purpose
Defines libunwind's understanding of AArch64 `jmp_buf` slot indexes needed when unwinding across `setjmp`/`longjmp` boundaries or NPTL-inspected buffers.

## Important APIs/Data Structures
- `JB_SP`, `JB_RP`, `JB_MASK_SAVED`, and `JB_MASK` define stack pointer, return pointer, and signal-mask bookkeeping indexes.
- The file notes these are intended to follow glibc jump-buffer conventions.

## Control Flow
No runtime logic exists; consumers index into a `jmp_buf` according to these constants.

## Dependencies
- Assumes a glibc-compatible AArch64 `jmp_buf` layout.

## Integration Points
- Included through the generic `include/tdep/jmpbuf.h` dispatcher for `__aarch64__`.
- Used by code that reconstructs unwind state from saved jump buffers.

## Risks
- The header contains `FIXME for AArch64`, which signals the offsets may be provisional.
- If glibc or another libc uses a different layout, recovered SP/RP or signal-mask handling will be wrong.

## Test/Build Signals
- Build signal: AArch64 jump-buffer consumers compile with defined indexes.
- Runtime signal: unwinding from or through `setjmp` state should recover correct stack and return addresses.
