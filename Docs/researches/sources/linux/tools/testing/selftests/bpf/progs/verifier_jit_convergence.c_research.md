# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_jit_convergence.c

## Purpose
This file tests verifier/JIT convergence for a branch pattern where conditional jumps and unconditional jumps can be optimized or patched during JIT emission. It is intended to prevent non-converging JIT passes.

## Important APIs/Data Structures
It defines `struct value_t` and a hash map `map_hash`, then uses a naked socket program with branch-heavy inline assembly. The map provides verifier-visible state for memory access and control-flow paths.

## Control Flow
The program performs map lookup and conditional branching in a way that can cause jump encodings to change size or direction during JIT convergence. It ultimately returns zero when accepted.

## Dependencies
The test depends on map lookup helper semantics, verifier branch validation, and architecture JIT convergence behavior. It uses BPF UAPI headers, libbpf helper macros, and `bpf_misc.h`.

## Integration Points
The selftest harness only expects successful load and return zero, but the real integration target is the JIT back end. The verifier must accept the program and the JIT must stabilize generated code.

## Risks
Architecture-specific JIT changes can reintroduce convergence bugs even if verifier behavior is unchanged. The test can be silent on interpreter-only configurations.

## Test/Build Signals
Expected signal is a successful socket program load and return value zero. On JIT-enabled runs, absence of JIT convergence failure or kernel warning is the meaningful regression signal.
