# Research: sources/linux/arch/xtensa/include/asm/syscall.h

## Purpose
- Implements Xtensa's syscall-introspection helpers so generic audit, ptrace, seccomp, and tracing code can inspect or rewrite syscall state.

## Important APIs/Data Structures
- `syscall_get_arch()`, `syscall_get_nr()`, `syscall_set_nr()`, `syscall_get_error()`, `syscall_get_return_value()`, and `syscall_set_return_value()`.
- `XTENSA_SYSCALL_ARGUMENT_REGS` and the `syscall_get_arguments()` / `syscall_set_arguments()` helpers that map Linux arguments onto Xtensa `areg[]` slots.
- Arch-specific syscall declarations for `xtensa_rt_sigreturn`, `xtensa_shmat`, and `xtensa_fadvise64_64`.

## Control Flow
- The helpers treat `regs->syscall` as the authoritative syscall number and `areg[2]` as the return or error register.
- Argument marshaling follows Xtensa's split register calling convention rather than a simple contiguous register block.

## Dependencies
- Depends on `asm/ptrace.h`, `linux/err.h`, and audit architecture IDs.

## Integration Points
- Used by syscall tracing in `ptrace.c`, generic seccomp and audit code, and low-level syscall-entry handling.

## Risks
- Argument-register mapping mistakes would silently break tracing and seccomp policy decisions even if the syscall implementation itself still works.

## Test/Build Signals
- Build signal is successful compilation of tracing and seccomp code.
- Runtime signals are correct syscall audit records, ptrace register views, and traced argument values.
