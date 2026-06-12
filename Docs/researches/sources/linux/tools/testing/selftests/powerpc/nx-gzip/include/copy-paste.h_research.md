# Research: sources/linux/tools/testing/selftests/powerpc/nx-gzip/include/copy-paste.h

## Purpose
Encapsulates PowerPC VAS `copy` and `paste` instruction encodings for user-space accelerator submissions.

## Important APIs/Data Structures
Defines instruction encoding macros `PPC_COPY`, `PPC_PASTE`, CR0 helpers, and inline functions `vas_copy()` and `vas_paste()`.

## Control Flow
`nxu_run_job()` calls `vas_copy()` on the CRB source and then `vas_paste()` on the mapped send-window address. `vas_paste()` returns condition-register status used to decide whether the paste succeeded or should be retried.

## Dependencies
Uses inline assembly and PowerPC instruction encodings; no external C library dependency beyond compiler support for GNU inline asm.

## Integration Points
Included by `gzip_vas.c` as the low-level primitive for placing NX work requests onto a VAS send window.

## Risks
Instruction encodings and CR0 interpretation are architecture-specific. Any compiler constraint or clobber mistake can corrupt registers or misread paste success.

## Test/Build Signals
Build success on PowerPC and successful paste return codes during NX jobs indicate the inline assembly contract is correct.
