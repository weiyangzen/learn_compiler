# Research: sources/llvm-project/clang/test/CodeGen/X86/ms-secure-hotpatch-cpp.cpp

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/ms-secure-hotpatch-cpp.cpp`
Purpose: checks Windows secure hotpatch metadata emission for a mangled C++ function name when compiling directly to OBJ. Important symbols are `this_gets_hotpatched`, `this_does_not_get_hotpatched`, and the mangled list entry `?this_gets_hotpatched@@YAHXZ`; `llvm-readobj --codeview` must show `S_HOTPATCHFUNC` only for the selected function. Integration role: ties frontend selection logic to CodeView debug record emission. Risk/study note: demonstrates that name matching is against mangled names in C++ mode.
