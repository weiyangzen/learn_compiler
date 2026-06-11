# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/Float16.c

Source group: `group-005716-98b70ae6d7f6`
Grouped report: `Docs/researches/groups/group-005716-98b70ae6d7f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/Float16.c`
Purpose: Checks how `_Float16` expressions on SystemZ are promoted/truncated under `-ffloat16-excess-precision={standard,none,fast}`. Important symbol is `f`, and the key behavior is whether operations occur in `half` or are promoted to `float` with truncation at return. Integration role is frontend semantic/codegen policy rather than target instruction selection. Risk/study note: the file isolates one expression form (`a*b + c*d`), so it is a useful pattern but not a complete precision-policy test matrix.
