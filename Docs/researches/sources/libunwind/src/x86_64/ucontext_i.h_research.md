# Research: sources/libunwind/src/x86_64/ucontext_i.h

## Purpose
Defines hard-coded byte offsets from `ucontext_t`/`mcontext_t` layouts to general-register, FP-state, and signal-mask fields on Linux, FreeBSD, and Solaris x86_64.

## Important APIs/Data Structures
`UC_MCONTEXT_GREGS_*`, `UC_MCONTEXT_FP*`, `UC_SIGMASK`, and related OS-specific constants.

## Control Flow
Pure preprocessor header with separate offset tables selected by compile-time OS macros.

## Dependencies
Consumed by the assembly context helpers, signal-frame handlers, and fast trace code.

## Integration Points
This header is a linchpin for [getcontext.S](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/getcontext.S), [setcontext.S](/home/sansha-2/Github/learn_compiler/sources/libunwind/src/x86_64/setcontext.S), `Gos-*`, and `Gtrace.c`.

## Risks
Any offset drift breaks the backend catastrophically because the code treats these constants as ABI truth.

## Test/Build Signals
There is no direct build target, but the listed signal and trace tests are only meaningful if these offsets are correct.
