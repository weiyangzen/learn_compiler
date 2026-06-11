# Research: sources/llvm-project/clang/test/CodeGenCXX/copy-constructor-elim.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/copy-constructor-elim.cpp`
Negative test that some copy constructor symbols are absent because copy elision occurred, plus an alignment-sensitive copy from an over-aligned global `gv1`. Key symbols are `C`, `S`, `X`, `foo`, and `f`; the main risk is generating a copy ctor call or a misaligned `memcpy`.
