# Research: sources/libunwind/include/tdep-s390x/jmpbuf.h

## Purpose
Defines Linux s390x `jmp_buf` indexes for stack pointer, return pointer, and signal-mask metadata.

## Important APIs/Data Structures
- `JB_SP`, `JB_RP`, `JB_MASK_SAVED`, and `JB_MASK`.
- Comments annotate the corresponding `__gregs` or mask fields.

## Control Flow
No runtime logic; the definitions are Linux-only via preprocessor guard.

## Dependencies
- Requires `__linux__`.

## Integration Points
- Included by the generic `tdep/jmpbuf.h` dispatcher on s390x.

## Risks
- Any libc layout change in the underlying `jmp_buf` breaks unwinding around saved contexts.

## Test/Build Signals
- Build signal: Linux s390x jump-buffer consumers compile.
- Runtime signal: SP/RP/mask extraction from saved contexts matches real `jmp_buf` layout.
