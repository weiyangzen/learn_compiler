# Research: sources/llvm-project/clang/test/Sema/builtins-bpf.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-bpf.c`
Purpose: verify BPF-specific reflection/preservation builtins for fields, types, and enum values. Important symbols are `__builtin_preserve_field_info`, `__builtin_preserve_type_info`, and `__builtin_preserve_enum_value`, exercised on structs, unions, typedefs, anonymous enums, and invalid non-field/non-constant cases. Dependencies/config: `bpf-pc-linux-gnu` plus DWARF v4, which matters because these builtins feed BPF CO-RE/debug metadata workflows. Risk/study note: the main semantic boundary is “expression shape” rather than normal C typing; field-access form and valid enum-value provenance are what this test protects.
