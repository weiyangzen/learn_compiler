# Research: sources/llvm-project/clang/test/CodeGenCXX/copy-elision.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/copy-elision.cpp`
Optimization-gap regression showing cases where Clang still materializes copies around conversion constructors in templates. Key templates are `test<A>` and `test<B>`; the `FIXME` comments matter, because the file documents known non-elided behavior rather than a desired optimization endpoint.
