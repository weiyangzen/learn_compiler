# Research: sources/libunwind/src/riscv/Gresume.c

## Purpose
Restores execution from a RISC-V cursor. It supports both normal local resumes via `setcontext()` and signal-frame resumes by rewriting the saved signal context and jumping back to the original trampoline.

## Important APIs/Data Structures
Important APIs are `riscv_local_resume()`, `unw_resume()`, and `establish_machine_state()`. Important fields are `c->uc`, `sigcontext_addr`, `sigcontext_sp`, `sigcontext_pc`, and the accessor table in `c->dwarf.as->acc`.

## Control Flow
For local resumes it copies the cursor IP into the saved machine context. Ordinary frames restore `ra` and call the arch-specific `setcontext()`. Signal frames copy scalar and FP state into the saved `sigcontext` and jump back to the saved trampoline PC with the saved SP. `establish_machine_state()` stages register values back through the address-space accessors before the final resume callback.

## Dependencies
Depends on `unwind_i.h`, `offsets.h`, `<ucontext.h>`, and the RISC-V `setcontext` assembly symbol.

## Integration Points
Integrates local cursor state mutation with actual control transfer and also supports nonlocal accessor-driven resume paths.

## Risks
Risks are architecture-sensitive: signal-frame resume assumes Linux `sigcontext` layout and manual trampoline re-entry, and the exhaustive register-copy loop depends on correct register classification.

## Test/Build Signals
Build signal is successful linkage to the arch-specific `setcontext`. Runtime signal requires explicit testing of ordinary and signal-frame resume paths.
