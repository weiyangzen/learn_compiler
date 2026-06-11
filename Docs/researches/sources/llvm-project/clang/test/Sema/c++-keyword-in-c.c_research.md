# Research: sources/llvm-project/clang/test/Sema/c++-keyword-in-c.c

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/c++-keyword-in-c.c`
Purpose: ensure C mode warns when identifiers conflict with C++ keywords while C++ mode rejects them as syntax/semantic errors. It tests globals, struct members, enumerators, tags, function names, parameters, alternative operator keywords, and conditionally-keyword cases (`module`, `import`, etc.). Dependencies/config: multiple `-verify` modes for C with warnings, plain C with no warnings, and C++2c with hard errors. Integration role: this is parser and diagnostic policy coverage for cross-language compatibility warnings. Study note: the file intentionally duplicates many cases in different declaration contexts because parser recovery differs per context.
