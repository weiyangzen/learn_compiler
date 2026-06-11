# Research: sources/llvm-project/clang/test/Sema/dllexport.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/dllexport.c`
Main C test for `dllexport` on variables and functions across several Windows-like triples. It covers invalid placements, redeclarations, linkage requirements, thread-local rejection, local-scope misuse, function declarations/definitions, inline cases, and precedence against `dllimport` via symbols like `GlobalRedecl*`, `redecl*`, and `Precedence*`. Integration role is ABI-facing attribute merging for export semantics; study note: this file is effectively the policy matrix for `dllexport` in C mode.
