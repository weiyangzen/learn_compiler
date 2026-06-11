# Research: sources/llvm-project/clang/test/CodeGen/bpf-O0.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bpf-O0.c`
Purpose: compile-only BPF regression for debug-enabled `-O0` lowering of `__builtin_btf_type_id` and `__builtin_preserve_type_info`. `foo` combines both builtins using `struct ss`. Integration role: ensures the unoptimized BPF pipeline still accepts these introspection builtins. Risk/study note: no IR assertions; failure mode was likely a crash or verifier issue.
