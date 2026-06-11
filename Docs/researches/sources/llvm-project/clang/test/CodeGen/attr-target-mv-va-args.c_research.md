# Research: sources/llvm-project/clang/test/CodeGen/attr-target-mv-va-args.c

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-target-mv-va-args.c`
Purpose: extends multiversioning tests to variadic functions and shows when Clang can use real ifuncs versus generated resolver wrappers on unsupported binaries like Windows, musl, and Fuchsia. Key symbols are the variadic `foo` overload set and `bar`; checks compare `@foo.ifunc` calls to `@foo.resolver(...)` calls. Integration is FMV dispatch for varargs ABI paths; risk is high because varargs calling convention and dispatcher signatures must match exactly.
