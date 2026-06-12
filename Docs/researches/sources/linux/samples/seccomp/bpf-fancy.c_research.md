# Research: sources/linux/samples/seccomp/bpf-fancy.c

## Purpose
Show a macro-generated seccomp BPF program with labels and argument validation.

## Important APIs/Data Structures
Uses macros from `bpf-helper.h`: `LOAD_SYSCALL_NR`, `SYSCALL`, `LABEL`, `JUMP`, `ARG`, comparison macros, `ALLOW`, and `DENY`. `struct bpf_labels` records symbolic label locations.

## Control Flow
Main builds a filter with unresolved labels, calls `bpf_resolve_jumps`, enables `NO_NEW_PRIVS`, installs the filter, then writes prompts, reads into a fixed buffer, echoes the buffer, and finally performs an intentionally overlong write that the filter kills.

## Dependencies
Requires seccomp filter support, `bpf-helper.c`, and UAPI headers.

## Integration Points
Demonstrates how a higher-level macro layer maps to classic BPF seccomp instructions.

## Risks
The filter compares pointer argument values against process-local addresses; changes to buffer/message storage would require corresponding policy updates.

## Test/Build Signals
Builds as `bpf-fancy`; expected runtime ends with process termination after the intentionally denied write.
