# Research: sources/libunwind/src/ppc32/ucontext_i.h

## Purpose
Defines compile-time offsets into PPC32 Linux and FreeBSD `ucontext` layouts so signal-frame and context code can address saved registers symbolically.

## Important APIs/Data Structures
Important content is the OS-specific index macros such as `CTR_IDX`, `XER_IDX`, `CCR_IDX`, `LINK_IDX`, and the exported offset macros `UC_MCONTEXT_GREGS_*` and `UC_MCONTEXT_FREGS_*`. Dummy context objects are used to derive byte offsets.

## Control Flow
Pure preprocessor control flow: choose Linux or FreeBSD layout, define offset helpers, then expand final macros for each saved register slot. Unsupported OSes hit `#error`.

## Dependencies
Depends on `compiler.h` and `<ucontext.h>`, and semantically on the host headers matching the expected machine-context layout.

## Integration Points
Signal-frame unwinding and any resume path that reads/writes saved PPC32 registers in `ucontext_t` depend on these offsets.

## Risks
Largest risk is layout drift across OS or libc revisions; the comments make clear these values were derived from specific kernel/system headers.

## Test/Build Signals
Compile-time compatibility with host `ucontext` headers is the build signal. Runtime signal is correct PPC32 signal-frame unwind behavior.
