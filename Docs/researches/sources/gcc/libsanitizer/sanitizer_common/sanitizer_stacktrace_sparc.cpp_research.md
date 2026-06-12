# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_stacktrace_sparc.cpp

## Purpose
This file provides the SPARC-specific fast unwinder, isolated from the generic implementation because SPARC register windows and stack bias rules are materially different. It ensures sanitizer stack capture works on SPARC ABIs.

## Important APIs/Data Structures
The only major API is `BufferedStackTrace::UnwindFast` for SPARC. Important constants are `STACK_BIAS` and the use of frame slots `14` and `15` for chain and return-address reconstruction.

## Control Flow
The unwinder flushes register windows to memory, tries to reconcile the caller-provided frame pointer with the current window chain, then walks valid aligned frames while reconstructing the return PC from `%o7` and converting it with `GetNextInstructionPc`. It stops on invalid frames, low addresses, or depth exhaustion.

## Dependencies
It depends on common sanitizer helpers, stacktrace types, and SPARC architecture/compiler macros. The implementation assumes access to privileged-looking but user-available window-flush instructions.

## Integration Points
This file overrides the generic `UnwindFast` for SPARC builds and feeds the same higher-level printing, stack-depot, and symbolization code as other architectures.

## Risks
SPARC frame walking depends on correct register-window flushing and stack-bias handling; either mistake corrupts the walk. The initial reconciliation loop only tries a limited number of windows, so unusual stacks may still lose frames.

## Test/Build Signals
The file only participates on SPARC builds. Useful signals are accurate frame chains in SPARC-specific unwind tests and absence of bogus PCs caused by `%o7` adjustment mistakes.
