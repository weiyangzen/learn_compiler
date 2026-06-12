# Research: sources/libunwind/src/x86_64/is_fpreg.c

## Purpose
Defines the x86_64 backend policy that no public libunwind register numbers are treated as floating-point registers here.

## Important APIs/Data Structures
`unw_is_fpreg()`.

## Control Flow
Always returns `0`; an older x87/XMM classification block exists under `#if 0` but is disabled.

## Dependencies
Only depends on `libunwind_i.h`.

## Integration Points
Used by `Gresume.c` while deciding whether to call `access_reg` or `access_fpreg`, and by any generic register API path that asks whether a register is FP-like.

## Risks
The backend is intentionally conservative, so callers cannot use this path for x87/XMM state even if the architecture supports it elsewhere.

## Test/Build Signals
Its behavior is visible indirectly in register-copy and resume tests; there is no direct test source in the subset.
