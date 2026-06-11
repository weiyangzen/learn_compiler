# Research: sources/llvm-project/clang/test/CodeGen/X86/ms-secure-hotpatch.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/ms-secure-hotpatch.c`
Purpose: baseline direct-OBJ hotpatch test using a plain text file of function names. Important symbols are the two noinline functions and the generated `S_HOTPATCHFUNC` CodeView record for only `this_gets_hotpatched`. Integration role: simplest end-to-end confirmation that file-based selection produces debugger-visible metadata. Risk/study note: compared with the C++ variant, this covers unmangled C identifiers.
