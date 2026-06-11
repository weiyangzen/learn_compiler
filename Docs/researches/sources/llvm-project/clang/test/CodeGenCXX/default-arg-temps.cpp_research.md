# Research: sources/llvm-project/clang/test/CodeGenCXX/default-arg-temps.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/default-arg-temps.cpp`
Purpose: covers temporary lifetime around default arguments in functions, constructors, arrays, delegating member initialization, and templates. Important symbols are `T`, `f`, `X`, namespaces `test1`/`test2`, and checks that ctor-call/dtor-call pairs wrap each default argument use. Risk: cleanup ordering is the key behavior; this file is good for studying how Clang scopes temporaries created for omitted arguments.
