# Research: sources/llvm-project/clang/test/Parser/cxx2c-oxford-variadic-comma.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/cxx2c-oxford-variadic-comma.cpp`
- Purpose: tests C++2c deprecation diagnostics for variadic functions declared without the comma before C-style `...`.
- Key details: covers abbreviated function templates (`auto...`), named packs, regular parameters, explicit object parameters (`this S...`), templates, lambdas, blocks, and function pointer type spellings. Warnings distinguish “deprecated without comma” from the semantic effect that the trailing `...` creates C varargs, with notes pointing to the preceding pack and suggested fix.
- Integration/risk/study notes: relies on `-fblocks` and `-verify`; this is parser-facing syntax recovery and warning quality, not semantic template behavior. Good file for studying ambiguity between pack ellipses and varargs ellipses.
