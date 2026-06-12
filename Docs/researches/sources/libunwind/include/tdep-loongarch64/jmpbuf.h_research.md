# Research: sources/libunwind/include/tdep-loongarch64/jmpbuf.h

## Purpose
Captures LoongArch64 `jmp_buf` slot indexes used by libunwind, with comments pointing to upstream glibc sources used as the reference.

## Important APIs/Data Structures
- `JB_SP`, `JB_RP`, `JB_MASK_SAVED`, and `JB_MASK`.
- Comments link to Loongson-maintained glibc files documenting the expected layout.

## Control Flow
There is no runtime logic; these are index constants for `jmp_buf` consumers.

## Dependencies
- Assumes the referenced LoongArch glibc layout remains stable.

## Integration Points
- Pulled in through `include/tdep/jmpbuf.h` for `__loongarch64`.
- Used when unwinding must interpret saved jump buffers.

## Risks
- The file depends on specific glibc branch layouts rather than an abstract ABI spec.
- Any libc variation will invalidate the offsets.

## Test/Build Signals
- Build signal: LoongArch64 jump-buffer-aware code compiles.
- Runtime signal: SP/RP and mask recovery from `jmp_buf` matches actual saved state.
