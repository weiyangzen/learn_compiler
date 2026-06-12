# Research: sources/linux/arch/powerpc/kernel/ptrace/ptrace32.c

## Purpose
`ptrace32.c` handles ptrace requests issued by 32-bit user processes, including the special case of a 32-bit tracer inspecting a 64-bit target on a 64-bit kernel.

## Important APIs/Data Structures
- `compat_arch_ptrace()`: main compat request dispatcher.
- FPR-index macros `FPRNUMBER`, `FPRHALF`, and `FPRINDEX` translate 32-bit ABI word indices into thread FP storage.
- Reuses shared helpers such as `ptrace_get_reg()`, `ptrace_put_reg()`, `arch_ptrace()`, and `task_user_regset_view()`.

## Control Flow
- `_3264` peek/poke requests first fetch an 8-byte target address from user memory, then read or write 4 bytes through `ptrace_access_vm()`.
- `PTRACE_PEEKUSR` and `PTRACE_POKEUSR` treat register indices as 32-bit words and special-case FPR layout accordingly.
- `PPC_PTRACE_PEEKUSR_3264` and `...POKEUSR_3264` let 32-bit tracers access 64-bit registers by selecting the high or low 32-bit half based on index parity.
- Compat `PTRACE_GETREGS` / `PTRACE_SETREGS` use `task_user_regset_view(current)` so the view matches the tracer ABI.
- Many requests simply delegate to native `arch_ptrace()` because the higher-level behavior is identical.
- Everything else falls back to `compat_ptrace_request()`.

## Dependencies
- Requires `CONFIG_COMPAT`.
- Depends on generic compat pointer handling, `ptrace_access_vm()`, and shared PowerPC ptrace helpers.

## Integration Points
- This is the compat gateway that preserves old 32-bit debugger expectations while allowing cross-width inspection of 64-bit tasks.
- It relies on the compat regset view assembled in `ptrace-view.c`.

## Risks
- Half-register access for `_3264` operations is endian- and layout-sensitive; mistakes here produce subtle debugger corruption rather than obvious crashes.
- The file mixes true compat semantics with delegation to native handlers, so consistency between those paths matters.

## Test/Build Signals
- Correct behavior depends on `CONFIG_COMPAT` builds and on the regset view selected by `task_user_regset_view(current)`.
- The abundance of explicit boundary checks around 32-bit indices and `PT_FPSCR32` is a strong signal that the compat ABI is tightly constrained.
