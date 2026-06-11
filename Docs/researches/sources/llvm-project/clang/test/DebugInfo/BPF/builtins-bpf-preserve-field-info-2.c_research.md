# Research: sources/llvm-project/clang/test/DebugInfo/BPF/builtins-bpf-preserve-field-info-2.c

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/BPF/builtins-bpf-preserve-field-info-2.c`
Purpose: extends field-info preservation to nested aggregate access (`arg->s.a`, `arg->s.b`). Important symbols are `struct s1`, `struct s2`, and the repeated nested `llvm.preserve.struct.access.index` calls. Study note: this guards path composition across multiple preserve-access steps.
