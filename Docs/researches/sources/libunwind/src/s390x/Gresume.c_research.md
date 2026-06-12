# Research: sources/libunwind/src/s390x/Gresume.c

## Purpose
Restores execution from an S390X cursor. It supports ordinary local resume through `setcontext()`, signal-frame resume by rewriting saved signal contexts and branching back to the original trampoline, and generic accessor-driven resume after machine-state staging.

## Important APIs/Data Structures
Important APIs are `s390x_local_resume()`, `unw_resume()`, and `establish_machine_state()`. Important fields are `c->uc`, `sigcontext_format`, `sigcontext_addr`, `sigcontext_sp`, `sigcontext_pc`, and `dwarf.args_size`.

## Control Flow
Copies the cursor IP into a local copy of the saved `ucontext`. Ordinary frames call `setcontext()`. Linux `sigframe` and `rt_sigframe` paths copy GPRs/FPRs/PSW address back into the saved signal context and branch manually to the original trampoline. `establish_machine_state()` stages readable registers through the address-space accessors and then adjusts `R15` by `args_size` if the DWARF engine reported caller-stack cleanup.

## Dependencies
Depends on `<stdlib.h>`, `unwind_i.h`, local accessors from `Ginit.c`, Linux signal-frame conventions, and `setcontext()`.

## Integration Points
Integrates cursor mutation with actual control transfer for both local and generic address-space resume paths.

## Risks
Major risks are signal-frame layout assumptions and the extra `args_size` stack adjustment on `R15`, which is easy to mishandle if conventions change.

## Test/Build Signals
Runtime signal requires explicit tests of ordinary resume, signal-frame resume, and frames with nonzero `args_size`.
