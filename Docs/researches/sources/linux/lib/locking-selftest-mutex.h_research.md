# Research: sources/linux/lib/locking-selftest-mutex.h

## Purpose
This small header is a mutex lock-class macro fragment for `locking-selftest.c`. It deliberately redefines generic macro names so the main selftest can include the same template blocks for different lock or interrupt-context variants.

## Important APIs/Data Structures
- `LOCK` maps to `ML` and `UNLOCK` maps to `MU`.
- `INIT` maps to `MI`.
- `RLOCK` and `WLOCK` are undefined because mutexes have no reader/writer split.

## Control Flow
- The file first undefines generic macro names from any previous template expansion.
- It then defines those names to the concrete lock or IRQ helper symbols used by the next included test template.
- There is no C runtime path; behavior is created by preprocessor expansion inside `locking-selftest.c`.

## Dependencies
- Depends on helper macros/functions defined earlier in `locking-selftest.c`.
- Included directly by `locking-selftest.c`; it is not meant to be compiled as a standalone header API.

## Integration Points
- Forms part of the macro template system that generates many lockdep selftest functions.
- Its definitions combine with `E`, `E1`, `E2`, and related template macros in the main file.

## Risks
- A wrong mapping changes many generated tests at once and can make failures hard to attribute.
- Because names are intentionally generic, include order is critical.
- Adding new generic macros requires careful undef/define discipline to avoid leakage between variants.

## Test/Build Signals
- Build signal: `locking-selftest.c` compiles after repeatedly including this fragment.
- Runtime signal: lockdep selftest output exercises the intended lock or IRQ context variant without unexpected failures.
