# Research: sources/llvm-project/clang/test/Preprocessor/bpf-predefined-macros.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/bpf-predefined-macros.c`
Purpose: verifies BPF target and CPU-version feature macros by observing which guarded declarations survive preprocessing. Important symbols/configuration: `__bpf__`, `__BPF__`, `__BPF_CPU_VERSION__`, and feature macros like `__BPF_FEATURE_JMP_EXT`, `ALU32`, `LDSX`, `MOVSX`, `GOTOL`, `MAY_GOTO`, `ATOMIC_MEM_ORDERING`, etc., across `-mcpu=v1..v4,generic,probe`. Dependencies: BPF target feature mapping in Clang driver/cc1. Integration role: protects source-level feature detection for eBPF programs. Risks: feature growth means this file likely needs steady maintenance; `probe` special-cases version 0. Study notes: nice example of testing macros by emitting declarations rather than `-dM`.
