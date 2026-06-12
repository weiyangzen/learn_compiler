# Research: sources/linux/arch/sparc/include/uapi/asm/psrcompat.h

## Purpose
Provides helper conversions between 64-bit SPARC `tstate` and legacy 32-bit PSR representation for compatibility code.

## Important APIs/Data Structures
- Re-declares 32-bit PSR masks and adds `PSR_V8PLUS` and `PSR_XCC` for the fake “64-bit CPU present” encoding.
- Inline helpers `tstate_to_psr()` and `psr_to_tstate_icc()` translate condition-code and control bits between formats.

## Control Flow
Compatibility code feeding 32-bit ptrace or signal interfaces converts a live 64-bit `tstate` into a synthetic PSR, and may later reconstruct ICC/XCC-related parts back into `tstate` with `psr_to_tstate_icc()`.

## Dependencies
Depends on `<asm/pstate.h>` for `TSTATE_*` definitions.

## Integration Points
Used by SPARC64 compatibility layers that expose 32-bit process state to user space.

## Risks
Translation correctness matters because the mapping is intentionally lossy/synthetic. The `PSR_V8PLUS` marker is a compatibility convention, not a hardware register value.

## Test/Build Signals
Header-only build signal. Runtime validation is correct 32-bit compatibility behavior in ptrace/signal code.
