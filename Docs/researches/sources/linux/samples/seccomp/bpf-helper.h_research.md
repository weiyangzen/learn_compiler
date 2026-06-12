# Research: sources/linux/samples/seccomp/bpf-helper.h

## Purpose
Provide macros and declarations for writing labeled seccomp classic BPF filters.

## Important APIs/Data Structures
Defines `struct bpf_labels`, label sentinel constants, action macros `ALLOW`/`DENY`, symbolic `JUMP`/`LABEL`, syscall and argument macros, endian-aware argument offsets, and 32/64-bit comparison macro expansions.

## Control Flow
The header expands high-level policy expressions into `struct sock_filter` initializer fragments. Runtime label resolution is delegated to functions declared here and implemented in `bpf-helper.c`.

## Dependencies
Depends on UAPI headers for BPF, seccomp, syscall numbers, endianness, and word size.

## Integration Points
Consumed by `bpf-fancy.c` and `bpf-helper.c`.

## Risks
Macro expansion is sensitive to architecture word size and endian handling. Policies using address comparisons depend on stable process addresses.

## Test/Build Signals
Compile-time success validates macro syntax for the target architecture; `bpf-fancy` exercises the generated instructions.
