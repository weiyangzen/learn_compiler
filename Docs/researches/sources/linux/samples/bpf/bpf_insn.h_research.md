# Research: sources/linux/samples/bpf/bpf_insn.h

## Purpose
Provides a small macro library for constructing raw `struct bpf_insn` arrays in userspace sample programs.

## Important APIs/Data Structures
Defines macros for ALU, MOV, immediate loads, map-fd pseudo loads, absolute packet loads, memory loads/stores, atomic operations, jumps, raw instructions, and exits. Important macros include `BPF_LD_MAP_FD`, `BPF_RAW_INSN`, `BPF_ATOMIC_OP`, `BPF_JMP_IMM`, and `BPF_EXIT_INSN`.

## Control Flow
No runtime flow in the header. Each macro expands to one or two `struct bpf_insn` initializers that user programs pass to `bpf_prog_load`.

## Dependencies
Depends on `struct bpf_insn` and BPF opcode/register constants from Linux BPF headers. It defines `BPF_PSEUDO_MAP_FD` if missing.

## Integration Points
Used by samples that hand-author BPF bytecode, including `sock_example.c`, `fds_example.c`, and `cookie_uid_helper_example.c`.

## Risks
Macros expose raw verifier-sensitive instruction details; wrong offsets, register lifetimes, or jump distances fail program loading. `BPF_LD_IMM64_RAW` emits two instructions, which callers must count correctly.

## Test/Build Signals
Successful load of bytecode samples through `bpf_prog_load` is the main signal. Verifier logs from `bpf_log_buf` help diagnose malformed instruction streams.
