# Research: sources/linux/kernel/entry/syscall_user_dispatch.c

## Purpose
`syscall_user_dispatch.c` implements syscall user dispatch, allowing a task or tracer to redirect syscalls issued outside an allowed user address range by forcing `SIGSYS`. This supports user-mode syscall emulation and compatibility layers.

## Important APIs/Data Structures
- `struct syscall_user_dispatch` in `task_struct` stores selector pointer, offset, length, and `on_dispatch` state.
- `syscall_user_dispatch()` is the entry-time filter.
- `set_syscall_user_dispatch()` configures dispatch for the current task.
- `syscall_user_dispatch_get_config()` and `syscall_user_dispatch_set_config()` expose ptrace configuration.
- `task_set_syscall_user_dispatch()` validates and writes a task's dispatch configuration.
- `trigger_sigsys()` builds a `SIGSYS` `kernel_siginfo` with syscall number, architecture, and call address.

## Control Flow
The entry filter first allows syscalls whose instruction pointer falls inside the configured allowed range and also allows architecture-recognized vDSO sigreturn. If a selector pointer is configured, it reads one byte from userspace: allow returns normally, block continues to dispatch, and invalid selector values force `SIGSYS`. A failed selector load forces `SIGSEGV`. For blocked syscalls, the code marks dispatch active, rolls back the syscall register state, and sends `SIGSYS`. Configuration validates mode-specific offsets and lengths, validates selector accessibility after untagging, updates task fields, and toggles `SYSCALL_USER_DISPATCH` syscall work.

## Dependencies
- Generic entry, scheduler, ptrace, prctl, syscall user dispatch, uaccess, signal, ELF, and task stack headers.
- Architecture helpers such as `syscall_get_arch()`, `syscall_get_nr()`, `syscall_rollback()`, and `arch_syscall_is_vdso_sigreturn()`.
- User access helpers `access_ok()`, `__get_user()`, `copy_to_user()`, and `copy_from_user()`.

## Integration Points
- Connected to `prctl()` through `set_syscall_user_dispatch()`.
- Connected to ptrace through get/set config helpers using `struct ptrace_sud_config`.
- Entry code invokes `syscall_user_dispatch()` when the task's syscall work bit is set.
- Signal delivery reports `SYS_USER_DISPATCH` through `SIGSYS`.

## Risks
- Offset and length arithmetic must reject overflow; inclusive mode intentionally inverts the range using wrap-around semantics.
- Selector access is validated at configuration time but read at syscall time, so user memory faults are still possible and become `SIGSEGV`.
- Incorrect rollback before signal delivery would leave syscall registers in an inconsistent state for emulation.
- The filter must exempt vDSO sigreturn to avoid breaking signal return paths.

## Test/Build Signals
- Built when `CONFIG_GENERIC_SYSCALL` includes `syscall_user_dispatch.o`.
- Tests should cover dispatch off, exclusive and inclusive modes, selector allow/block/invalid states, selector fault behavior, ptrace configuration, and vDSO sigreturn exemption.
- Runtime signals are `SIGSYS` with `SYS_USER_DISPATCH`, `SIGSEGV` on selector access failure, and normal syscall execution for allowed cases.
