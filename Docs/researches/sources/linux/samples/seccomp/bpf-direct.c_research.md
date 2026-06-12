# Research: sources/linux/samples/seccomp/bpf-direct.c

## Purpose
Demonstrate direct seccomp classic BPF filtering on x86, including trapping a syscall to emulate stderr writes.

## Important APIs/Data Structures
Uses `struct sock_filter`, `struct sock_fprog`, `struct seccomp_data`, `prctl(PR_SET_NO_NEW_PRIVS)`, `prctl(PR_SET_SECCOMP)`, and a `SIGSYS` handler that edits `ucontext_t` registers.

## Control Flow
On x86, main installs the SIGSYS emulator and seccomp filter. The filter allows signal returns, exits, stdin reads, stdout writes, traps stderr writes, and kills other syscalls. The program then performs raw `syscall` reads/writes; trapped stderr writes are redirected to stdout by the signal handler.

## Dependencies
Requires x86 register definitions and seccomp filter support.

## Integration Points
Integrates userspace signal handling, raw syscalls, classic BPF seccomp, and architecture register layouts.

## Risks
Architecture-specific register handling is fragile. The emulator intentionally ignores robust write error handling and only handles stderr `write`.

## Test/Build Signals
Builds as `bpf-direct`; runtime should prompt for input, echo it, and prefix stderr output with `[ERR]` on stdout.
