# Research: sources/linux/kernel/entry/syscall-common.c

## Purpose
`syscall-common.c` provides out-of-line syscall tracepoint wrappers so tracepoint code is not duplicated in generic syscall entry paths.

## Important APIs/Data Structures
- `trace_syscall_enter()` emits `trace_sys_enter()` and rereads the syscall number.
- `trace_syscall_exit()` emits `trace_sys_exit()`.
- `CREATE_TRACE_POINTS` instantiates syscall tracepoints from `trace/events/syscalls.h`.

## Control Flow
On syscall entry, the wrapper records the initial syscall trace event, then calls `syscall_get_nr(current, regs)` because probes or BPF programs attached to the tracepoint may have changed the syscall number. On syscall exit, the wrapper emits the exit tracepoint with the return value.

## Dependencies
- Generic entry declarations from `linux/entry-common.h`.
- Syscall tracepoint definitions from `trace/events/syscalls.h`.
- Architecture-specific `syscall_get_nr()` behavior through the generic syscall interface.
- Optional tracing and BPF/probe infrastructure that can attach to syscall tracepoints.

## Integration Points
- Built with generic syscall support and called by syscall entry/exit code.
- Provides a stable tracepoint layer for ftrace, perf, BPF, and other tracing consumers.
- The entry wrapper's reread behavior integrates with tracepoint consumers that rewrite syscall numbers.

## Risks
- Callers must use the returned syscall number after entry tracing, or they can ignore tracepoint-induced changes.
- Tracepoints can add overhead on hot syscall paths.
- Incorrect tracepoint instantiation would break syscall tracing globally.

## Test/Build Signals
- Built when `CONFIG_GENERIC_SYSCALL` selects `syscall-common.o`.
- Build should instantiate syscall tracepoints exactly once in this translation unit.
- Runtime tests include tracing syscall enter/exit events and verifying modified syscall numbers are observed after `trace_syscall_enter()`.
