# Research: sources/llvm-project/clang/test/Sema/wasm-refs-and-tables.c

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/Sema/wasm-refs-and-tables.c`
Regression test for Clang Sema rules around WebAssembly reference types and tables in C and C++; `RUN` uses `wasm32`, `+reference-types`, and separate verify prefixes for `conly`/`cpp`. Key symbols are `__externref_t` globals, zero-length static tables, `__funcref` typedefs, and `func()` covering address-taking, `sizeof`/`_Alignof`, varargs, parameters, returns, comparisons, casts, and local declarations; risk is high diagnostic brittleness because this file encodes the current ABI-facing policy that refs are sizeless, tables are only static zero-length globals, and pointers/tables are intentionally restricted.
