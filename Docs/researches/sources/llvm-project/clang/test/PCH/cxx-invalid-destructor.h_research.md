# Research: sources/llvm-project/clang/test/PCH/cxx-invalid-destructor.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/cxx-invalid-destructor.h`
Purpose: invalid-class fixture where `Foo` declares `~Base();` instead of `~Foo();`. Dependencies/integration: used solely to create a broken PCH. Risk/study note: intentionally ill-formed.
