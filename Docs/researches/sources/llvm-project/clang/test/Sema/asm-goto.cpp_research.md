# Research: sources/llvm-project/clang/test/Sema/asm-goto.cpp

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/asm-goto.cpp`
Purpose: Sema regression test for `asm goto` control-flow restrictions in C++, especially interaction with destructors, VLAs, labels, indirect goto, cleanup attributes, and statement expressions. Key symbols are `test1`..`test4`, local classes `S`/`T`, and `expected-error` / `expected-note` annotations tied to lifetime rules. Dependencies are Clang C++ front-end diagnostics plus x86/i386 and x86_64 triples from the `RUN` lines. Integration role: locks down jump analysis shared with ordinary `goto`/computed goto so backend-oriented GNU asm extensions do not bypass C++ object lifetime checks. Risks/study notes: subtle note placement matters because diagnostics distinguish “possible target” from “jump bypasses variable with non-trivial destructor”; `cleanup` variables are intentionally non-errors here.
