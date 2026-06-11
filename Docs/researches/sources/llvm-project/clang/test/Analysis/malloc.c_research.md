# Research: sources/llvm-project/clang/test/Analysis/malloc.c

Source group: `group-005042-8bcd702b37d3`
Grouped report: `Docs/researches/groups/group-005042-8bcd702b37d3_research.md`

## `sources/llvm-project/clang/test/Analysis/malloc.c`
- Purpose: the primary broad-spectrum malloc-checker test file covering tainted sizes, leaks, double frees, realloc/reallocf semantics, zero-size allocations, escapes, system-call exceptions, pointer offsets, function pointers, globals/statics, and numerous historical regressions.
- Key configuration: `core`, `unix`, expr-inspection, taint propagation/allocation, unreachable-code; warnings suppressed for some language quirks.
- Important symbols: standard allocators plus `strdup` family, escape helpers, many structs, system-header shims, and a very large set of focused `test*`/`radar*`/`PR*` cases.
- Dependencies: simulator header provides libc/system APIs that influence escape and ownership modeling.
- Integration role: serves as the central behavioral contract for `unix.Malloc` and related taint checkers across C code.
- Risks/study notes: contains many documented false negatives and `FIXME`s, so it is valuable both as regression coverage and as a map of current checker limitations.
