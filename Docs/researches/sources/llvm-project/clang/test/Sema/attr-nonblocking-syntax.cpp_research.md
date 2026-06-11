# Research: sources/llvm-project/clang/test/Sema/attr-nonblocking-syntax.cpp

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-nonblocking-syntax.cpp`
Purpose: AST-shape test for where `nonblocking`/`blocking`/`nonallocating`/`allocating` attach in declarations, typedefs, fields, blocks, lambdas, and dependent expressions. It depends on `-ast-dump` plus `FileCheck`; integration role is proving canonical attributed types and override propagation, which is critical for later effect analysis and type conversion diagnostics.
