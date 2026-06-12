# Research: sources/linux/arch/mips/lib/strnlen_user.S

## Purpose
- Implements the low-level `__strnlen_user_asm` helper that measures a user string length up to a maximum and includes the terminating NUL in the returned count.

## Important APIs/Data Structures
- `__strnlen_user_asm` is exported and returns the size including NUL, capped at the supplied maximum, or zero on fault.

## Control Flow
- The loop advances a pointer from the user start toward the stop address, loading one byte at a time with legacy or EVA instructions, and exits on NUL or limit reached.
- If an exception occurs during user access, the fixup path returns zero.

## Dependencies
- Depends on MIPS assembly helper headers, export infrastructure, exception-table support, and optional EVA behavior.

## Integration Points
- Forms the architecture-specific core of `strnlen_user()` for MIPS.

## Risks
- As a user-memory primitive, it must get fault semantics and limit handling exactly right to avoid overreads or confusing callers.

## Test/Build Signals
- Correct returned lengths and zero-on-fault behavior are the practical validation points.
