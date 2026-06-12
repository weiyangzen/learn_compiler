# Research: sources/linux/arch/mips/kernel/scall64-n32.S

## Purpose
This file implements the n32 compatibility syscall entry path on 64-bit MIPS kernels.

## Important APIs/data structures
- Entry point `handle_sysn32` (or `handle_sys` when no o32 compat path exists).
- Exported syscall table `sysn32_call_table` from `syscall_table_n32.h`.
- Shared trace integration through `TI_SYSCALL`, saved `pt_regs`, and `syscall_trace_enter`.

## Control flow
The handler optionally performs the initial trap-frame save if o32 compat did not already do so, checks whether the syscall number falls within the n32 ABI range, advances EPC, saves restart state, stores the syscall number in thread info, optionally invokes `syscall_trace_enter`, dispatches through the n32 table, and writes the return value and error flag back into the saved frame. If the syscall number is not in the n32 range, control falls through to the n64 handler.

## Dependencies
It depends on 64-bit trap-frame layout, thread-info flag handling, the generated n32 syscall table, and the tracing/exit helpers shared with other MIPS syscall stubs.

## Integration points
This file is the compat ABI bridge between user n32 binaries and the common MIPS syscall, ptrace, seccomp, and audit layers. It chains directly into `handle_sys64` when a number is not an n32 syscall.

## Risks
Because the file can act as either a primary handler or a chained compat handler, configuration-dependent save/skip logic must stay exactly aligned with surrounding syscall entry code. ABI-range errors would incorrectly dispatch to n64 or mis-handle restart semantics.

## Test/build signals
Build signals include correct generation of the n32 table and successful linkage with the common syscall-exit path. Runtime validation comes from n32 process syscall execution, tracing, seccomp behavior, and clean handoff to n64 handling for non-n32 numbers.
