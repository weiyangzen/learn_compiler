# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/coerced-ptr.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/coerced-ptr.c`
Purpose: validates coerced pointer-valued aggregate returns on Windows x64 annotate call, `inttoptr`, and field store as one source atom. Important symbols are `Ptr`, `getPtr`, and `f()`. Integration is ABI coercion plus reconstruction of aggregate fields; risk is target ABI/canonicalization changes.
