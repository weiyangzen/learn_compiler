# Research: sources/llvm-project/clang/test/DebugInfo/BPF/builtins-bpf-preserve-field-info-4.c

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/DebugInfo/BPF/builtins-bpf-preserve-field-info-4.c`
Purpose: validates `__builtin_preserve_enum_value` constant-string encoding and metadata association for enum/typedef-enum values, including signed and large unsigned cases. Key symbols are enums `AA`, typedef `__BB`, globals `@0`..`@5`, and `llvm.bpf.preserve.enum.value`. Risk: textual `"NAME:VALUE"` encodings and signedness handling are explicit and brittle.
