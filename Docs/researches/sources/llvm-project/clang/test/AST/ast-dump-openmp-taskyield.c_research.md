# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-taskyield.c

Source group: `group-005023-46f98b4846d5`
Grouped report: `Docs/researches/groups/group-005023-46f98b4846d5_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-taskyield.c`
- Purpose: minimal AST regression for standalone `#pragma omp taskyield`.
- Important symbols/configuration: uses the same AST-dump/FileCheck setup; the only expected node is `OMPTaskyieldDirective`, also marked `openmp_standalone_directive`.
- Dependencies/integration role: complements `taskwait` by checking another synchronization/control directive that should remain bodyless in the AST.
- Risks/study notes: just as brittle as `taskwait` to representational changes; the file is mainly valuable as a compact canary for directive spelling and standalone-node classification.
