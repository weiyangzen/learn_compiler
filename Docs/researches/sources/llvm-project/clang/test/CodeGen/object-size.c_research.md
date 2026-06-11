# Research: sources/llvm-project/clang/test/CodeGen/object-size.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/object-size.c`
Purpose: broad C regression suite for `__builtin_object_size` / dynamic variant interaction with fortified `strcpy`, side effects, pointer arithmetic, arrays, structs, flex-array-like members, incomplete types, and nested aggregates.  
Important symbols/configuration: macro-wrapped `strcpy`, helper `__inline_strcpy_chk`, globals `gbuf/gp/gi/gj`, many `test1`-`test37`, and direct `llvm.objectsize` checks.  
Dependencies/integration: constant evaluation, lvalue/pointer provenance tracking, fortify builtin selection, and fallback to LLVM `objectsize` intrinsics when compile-time resolution is impossible.  
Risks/study notes: central reference for object-size semantics in C; type 3 is repeatedly documented as conservative because LLVM lacks enough information.
