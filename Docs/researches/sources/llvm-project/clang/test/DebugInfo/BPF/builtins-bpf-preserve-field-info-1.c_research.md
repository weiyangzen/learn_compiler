# Research: sources/llvm-project/clang/test/DebugInfo/BPF/builtins-bpf-preserve-field-info-1.c

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/BPF/builtins-bpf-preserve-field-info-1.c`
Purpose: verifies `__builtin_preserve_field_info` lowering on struct and union fields, including bit-fields. Key symbols are macro `_`, `struct s1`, `union u1`, `unit1`, `unit2`, and the preserve-access plus `llvm.bpf.preserve.field.info` intrinsic chain. Integration is BPF relocation/debug provenance for field queries.
