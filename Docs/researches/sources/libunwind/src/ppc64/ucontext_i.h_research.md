# Research: sources/libunwind/src/ppc64/ucontext_i.h

## Purpose
Defines compile-time offsets into PPC64 Linux and FreeBSD `ucontext` layouts, including vector-register save state. It lets signal-frame and context code address saved registers symbolically.

## Important APIs/Data Structures
Important content includes index macros for `NIP`, `MSR`, `CTR`, `LINK`, `XER`, `CCR`, Linux `UC_MCONTEXT_V_REGS`, and exported `UC_MCONTEXT_GREGS_*`, `UC_MCONTEXT_FREGS_*`, and `UC_MCONTEXT_VREGS_*` offset macros.

## Control Flow
Pure preprocessor control flow: select Linux or FreeBSD layout, derive byte offsets from dummy context objects and a dummy `vrregset_t`, and expose final macros. Unsupported OSes hit `#error`.

## Dependencies
Depends on `<ucontext.h>` and on the host OS exposing the expected PPC64 machine-context layout.

## Integration Points
Used heavily by PPC64 signal-frame step and resume logic when rebuilding register locations from saved contexts.

## Risks
Main risk is layout drift, especially around Linux vector save state where `v_regs` is indirect rather than inline.

## Test/Build Signals
Build signal is compile-time compatibility with host headers; runtime signal is correct PPC64 signal-frame unwind and resume behavior.
