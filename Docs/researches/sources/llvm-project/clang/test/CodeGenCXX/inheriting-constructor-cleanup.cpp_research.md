# Research: sources/llvm-project/clang/test/CodeGenCXX/inheriting-constructor-cleanup.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/inheriting-constructor-cleanup.cpp`
- Purpose: checks destructor cleanup order for parameters and bases when an inherited constructor is inlined, with and without exceptions.
- Important symbols/config: temporaries `S1`, `S2`, base `Base(const S1&, const S2&, const char*, ...)`, `NonTrivialDtor`, `Inheritor : NonTrivialDtor, Base`, function `f()`.
- Dependencies/integration: Darwin x86_64, with/without `-fcxx-exceptions`; checks normal path and EH cleanup path.
- Risks/study notes: subtle ordering test; important that parameter temporaries are destroyed after the constructed object / partial object cleanup.
