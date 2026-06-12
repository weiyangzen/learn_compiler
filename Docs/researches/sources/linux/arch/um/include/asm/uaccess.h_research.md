# Research: sources/linux/arch/um/include/asm/uaccess.h

## Purpose
- Supplies UML-specific architecture glue for `uaccess.h`, overriding or augmenting the generic Linux asm contract where UML needs custom behavior.

## Important APIs/Data Structures
- Primary callable surface includes `__access_ok`, `raw_copy_from_user`, `raw_copy_to_user`, `__clear_user`, `__addr_range_nowrap`.
- Important constants/macros include `INLINE_COPY_FROM_USER`, `INLINE_COPY_TO_USER`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Call sites most often enter through helpers such as `__access_ok`, with all execution happening in the including compilation unit.
- Preprocessor inclusion of `asm/elf.h`, `linux/unaligned.h`, `sysdep/faultinfo.h`, `asm-generic/uaccess.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `asm/elf.h`, `linux/unaligned.h`, `sysdep/faultinfo.h`, `asm-generic/uaccess.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Most dependencies are architecture glue points: generic asm headers provide defaults, and this file narrows them for UML where needed.

## Integration Points
- Integration happens implicitly whenever generic kernel code includes the UML asm directory and picks up these overrides instead of another architecture's behavior.

## Risks
- ABI and input-parsing behavior are worth watching because malformed command-line text or user buffers can steer early boot or low-level access paths.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
