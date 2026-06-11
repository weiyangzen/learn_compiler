# Research: sources/llvm-project/clang/test/CodeGen/X86/ms-secure-hotpatch-bad-file.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/ms-secure-hotpatch-bad-file.c`
Purpose: verifies `-fms-secure-hotpatch-functions-file` fails cleanly when the file is missing. Important symbols are just two noinline functions; the real assertion is the `clang_cl` stderr message `failed to open hotpatch functions file`. Integration role: guards command-line error handling before codegen. Risk/study note: the function bodies are placeholders to keep the TU nontrivial; no hotpatch metadata is expected.
