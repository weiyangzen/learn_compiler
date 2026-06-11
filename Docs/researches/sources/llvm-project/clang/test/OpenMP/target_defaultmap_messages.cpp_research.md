# Research: sources/llvm-project/clang/test/OpenMP/target_defaultmap_messages.cpp

Source group: `group-005921-146bd242c290`
Grouped report: `Docs/researches/groups/group-005921-146bd242c290_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_defaultmap_messages.cpp`
- Purpose: semantic/diagnostic coverage for malformed or conflicting `defaultmap` clauses across OpenMP 4.5, 5.0, 5.1, 5.2, and 6.0.
- Important configuration: multiple `-verify` modes (`expected`, `omp45`, `omp5`, `omp51`, `omp5x`, `omp-ge52`, `omp60`) and feature macros (`OMP5`, `OMP51`). The same source is intentionally reinterpreted under different standard versions.
- Important symbols/checks: `tmain` and `main` contain malformed syntax, duplicate category clauses, unsupported keywords (`storage` before 6.0), and `defaultmap(none: ...)` enforcement cases for globals, arrays, aggregates, VLAs, and nested `target`+`parallel`.
- Dependencies: depends on Clang Sema/OpenMP parser wording stability and version-gated clause grammar. There is no IR contract here; the assertions are entirely diagnostic.
- Integration role: protects the language front-end’s parsing rules and data-sharing enforcement before CodeGen runs.
- Risks/study notes: this file is sensitive to exact diagnostic text and to OpenMP-version splits. The important semantic rule is “at most one defaultmap per variable category,” which changed from a blanket duplicate-clause rule in 4.5 to category-specific enforcement in later versions.
