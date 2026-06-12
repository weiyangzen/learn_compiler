# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_arena_globals1.c

## Purpose
This program tests arena global variable reservation and relocation behavior. It ensures global data mapped into an arena can be reserved and addressed consistently.

## Important APIs and Data Structures
The central map is `arena`. Macros define arena and global page counts. The entry points `check_reserve1` and `check_relocation` are syscall programs annotated `__success __retval(0)`. The main helper is `bpf_arena_reserve_pages`.

## Control Flow
`check_reserve1` reserves arena pages covering global storage expectations. `check_relocation` validates that compiler/libbpf relocations for arena-backed globals produce usable addresses.

## Dependencies
The source depends on experimental arena support, arena common definitions, BPF tracing helpers, and verifier annotations.

## Integration Points
The verifier/selftest runner loads the object and runs syscall programs to validate arena global setup.

## Risks
Relocation behavior depends on libbpf and compiler-generated BTF/relocation records. Page-size assumptions are encoded in macros.

## Test/Build Signals
Both syscall programs should load and return zero.
