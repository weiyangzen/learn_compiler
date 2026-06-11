# Research: sources/llvm-project/clang/test/CodeGen/cfi-icall-with-abi-tag.cpp

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cfi-icall-with-abi-tag.cpp`
- Purpose: regression test for CFI indirect-call handling in the presence of C++20 templates, lambdas, and an `__abi_tag__`-annotated type.
- Important symbols/configuration: `transform_view` carries `__attribute__((__abi_tag__("v1")))`; `Call::GenerateCode` instantiates layered templates/ranges.
- Dependencies/integration: no `FileCheck` patterns beyond successful assembly emission; the test exists to ensure codegen survives this mangling-heavy path.
- Risks/study notes: since there are no explicit checks, failures are expected to be crashes or malformed IR/assembly rather than semantic mismatches.
