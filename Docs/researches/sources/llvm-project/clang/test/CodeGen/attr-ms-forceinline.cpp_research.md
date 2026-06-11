# Research: sources/llvm-project/clang/test/CodeGen/attr-ms-forceinline.cpp

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-ms-forceinline.cpp`
Purpose: tests MSVC-style `[[msvc::forceinline]]` and `[[msvc::forceinline_calls]]` in both MSVC and non-MSVC triples with `-fms-extensions`. Key symbols are `foo`, the lambda in `call_lambda`, `bar`, and `call_bar`, with checks on both function attributes and call-site `alwaysinline`. Integration is attribute spelling compatibility and call-site lowering; study note is that `forceinline_calls` affects the call instruction, not the callee definition.
