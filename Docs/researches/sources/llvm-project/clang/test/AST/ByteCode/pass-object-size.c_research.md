# Research: sources/llvm-project/clang/test/AST/ByteCode/pass-object-size.c

Source group: `group-005013-09aa7614c4ef`
Grouped report: `Docs/researches/groups/group-005013-09aa7614c4ef_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/pass-object-size.c`
- Purpose: codegen test for `pass_object_size` / `pass_dynamic_object_size` attributes and the hidden size arguments passed into annotated parameters. `FileCheck` confirms direct constants or `llvm.objectsize` calls are threaded into callees instead of recomputed there.
- Important symbols are macros `PS` / `PDS`, functions `ObjectSize0..3`, `DynamicObjectSize0..3`, and `test1`’s stack-object and `malloc` call sites. Integration role is ABI/codegen contract coverage for object-size passing; risk is argument lowering mismatch or accidentally emitting builtin queries in the callee.
