# Research: sources/llvm-project/clang/test/CodeGen/indirect-tls-seg-refs.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/indirect-tls-seg-refs.c`
Purpose: verifies `-mno-tls-direct-seg-refs` turns into the `"indirect-tls-seg-refs"` function attribute, while the default mode does not. The only symbol is `test1`. Dependencies are x86 target feature flag plumbing into function attrs. Integration role is backend codegen steering for TLS access form.
