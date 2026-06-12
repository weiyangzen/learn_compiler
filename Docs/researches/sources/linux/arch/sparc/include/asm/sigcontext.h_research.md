# Research: sources/linux/arch/sparc/include/asm/sigcontext.h

## Purpose
SPARC signal-context layouts for saving register windows and user-visible trap state during signal delivery.

## Important APIs/Data Structures
- Key macros/constants: `__SUNOS_MAXWIN`, `__SIGC_MAXWIN`.
- Important data structures/types: `sigcontext32`, `reg_window32`, `sigcontext`, `psr`, `wsaved`.

## Control Flow
The flow is register decoding and result encoding. Generic tracing, audit, seccomp, and restart logic call these helpers to identify whether a trap frame is a syscall frame, extract the syscall number or arguments, and mark success or failure by manipulating the architecture carry bits.

## Dependencies
- Direct includes: `<asm/ptrace.h>`, `<uapi/asm/sigcontext.h>`.
- UAPI coupling is explicit, so user-visible ABI drift matters.

## Integration Points
Its integration points are the subsystems named by its includes and externs: other SPARC architecture code includes this header to share one low-level contract instead of duplicating register layouts or helper prototypes.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- Trap-frame and register-window layout changes have especially high blast radius because both C and assembly code consume them.

## Test/Build Signals
This is a SPARC header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it. Any build or export step that checks UAPI compatibility is relevant because some definitions are shared with user space.
