# Research: sources/llvm-project/clang/test/DebugInfo/BPF/builtins-bpf-preserve-field-info-3.c

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/BPF/builtins-bpf-preserve-field-info-3.c`
Purpose: checks `__builtin_preserve_type_info` on structs, typedefs, and enums, both from values and null-pointer dereferences in unevaluated builtin contexts. Key symbols are `struct s`, typedef `__int`, enum `AA`, and `llvm.bpf.preserve.type.info`. Integration is BPF type-provenance emission tied to debug metadata nodes.
