# Research: sources/linux/arch/sparc/include/asm/signal.h

## Purpose
SPARC signal ABI flags and restorer capabilities layered on top of the UAPI signal definitions.

## Important APIs/Data Structures
- Key macros/constants: `__ARCH_HAS_KA_RESTORER`, `__ARCH_HAS_SA_RESTORER`.

## Control Flow
The flow is register decoding and result encoding. Generic tracing, audit, seccomp, and restart logic call these helpers to identify whether a trap frame is a syscall frame, extract the syscall number or arguments, and mark success or failure by manipulating the architecture carry bits.

## Dependencies
- Direct includes: `<linux/personality.h>`, `<linux/types.h>`, `<uapi/asm/signal.h>`.
- UAPI coupling is explicit, so user-visible ABI drift matters.

## Integration Points
The integration surface is user-visible signal delivery, sigreturn, and kernel restorer logic.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.

## Test/Build Signals
This is a SPARC header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it. Any build or export step that checks UAPI compatibility is relevant because some definitions are shared with user space.
