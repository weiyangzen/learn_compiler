# Research: sources/llvm-project/clang/test/AST/address_space_attribute.cpp

Source group: `group-005013-09aa7614c4ef`
Grouped report: `Docs/researches/groups/group-005013-09aa7614c4ef_research.md`

## `sources/llvm-project/clang/test/AST/address_space_attribute.cpp`
- Purpose: AST-dump formatting regression test ensuring `address_space` attributes print before the pointee type while other type attributes like `noderef` keep their normal placement. It tests template-dependent and `[[clang::address_space]]` spellings.
- Important symbols are `func<I>()`, locals `x/a/y/z`, and `func2()` instantiating `func<2>()`. Integration role is AST serialization/printing stability; risk is cosmetic but important for tooling/tests that diff AST dumps.
