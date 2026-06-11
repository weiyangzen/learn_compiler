# Research: sources/llvm-project/clang/test/CodeGen/X86/ms-secure-hotpatch-lto.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/ms-secure-hotpatch-lto.c`
Purpose: checks hotpatch marking survives into LLVM bitcode during LTO. Important symbols are two noinline functions, with `this_gets_hotpatched` expected to carry the `"marked_for_windows_hot_patching"` function attribute and the other not. Integration role: ensures the frontend selection is preserved in IR, not only direct object emission. Risk/study note: this isolates attribute propagation from downstream object-file metadata generation.
