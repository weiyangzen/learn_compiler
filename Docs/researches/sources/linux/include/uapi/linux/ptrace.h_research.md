# Research: sources/linux/include/uapi/linux/ptrace.h

## Purpose
Defines ptrace request constants, option/event flags, and auxiliary structures for process tracing and inspection.

## Important APIs/Data Structures
Important structures include `ptrace_peeksiginfo_args`, `seccomp_metadata`, `ptrace_syscall_info`, `ptrace_rseq_configuration`, and `ptrace_sud_config`; constants cover seize/listen/interrupt, siginfo peeking, seccomp metadata, syscall-info queries, rseq configuration, and syscall user dispatch configuration.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 0 ioctl-style command encodings. Representative structs: `ptrace_peeksiginfo_args`, `seccomp_metadata`, `ptrace_syscall_info`, `ptrace_rseq_configuration`, `ptrace_sud_config`. Representative enums: none found in this header. Representative macros: `_UAPI_LINUX_PTRACE_H`, `PTRACE_TRACEME`, `PTRACE_PEEKTEXT`, `PTRACE_PEEKDATA`, `PTRACE_PEEKUSR`, `PTRACE_POKETEXT`, `PTRACE_POKEDATA`, `PTRACE_POKEUSR`, `PTRACE_CONT`, `PTRACE_KILL`, `PTRACE_SINGLESTEP`, `PTRACE_ATTACH`, `PTRACE_DETACH`, `PTRACE_SYSCALL`, `PTRACE_SETOPTIONS`, `PTRACE_GETEVENTMSG`.

## Control Flow
A tracer issues `ptrace` requests against a tracee; the kernel stops the task at events, fills request-specific structs, updates options/configuration, and exposes syscall, seccomp, rseq, or signal state.

## Dependencies
Includes `linux/types.h`; many architecture-specific ptrace register definitions live elsewhere. Direct includes: `linux/types.h`, `asm/ptrace.h`. Include guard: `_UAPI_LINUX_PTRACE_H`.

## Integration Points
Used by debuggers, strace, crash handlers, sandbox monitors, checkpoint/restore tooling, seccomp tooling, and language runtimes.

## Risks
Ptrace is highly compatibility-sensitive and security-sensitive. Struct sizing, event flag semantics, and architecture-specific regset interactions must remain exact for tracers.

## Test/Build Signals
Signals include ptrace selftests, strace/gdb compatibility, seccomp tracing tests, rseq and syscall-user-dispatch tests, and compat-mode request tests.
