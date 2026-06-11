# Research: sources/llvm-project/clang/test/OpenMP/declare_mapper_messages.c

Source group: `group-005847-492f56704025`
Grouped report: `Docs/researches/groups/group-005847-492f56704025_research.md`

## `sources/llvm-project/clang/test/OpenMP/declare_mapper_messages.c`
- Purpose: negative parser/sema diagnostics test for C `declare mapper` and mapper use syntax across OpenMP 5.0/5.1/5.2/6.0 spellings.
- Important symbols/config: version-specific verify prefixes (`omp50`, `omp51`, `omp52`, `omp60`), malformed directives, illegal identifiers (`++`), redefinition of `default`, invalid mapper target types, iterator diagnostics, target/target update misuse cases.
- Dependencies: OpenMP parser, version-gated syntax, verify-comment diagnostics harness.
- Integration role: defines expected user-facing errors and warnings for malformed mapper declarations and bad mapper references in mapping clauses.
- Risks/study notes: useful for understanding accepted grammar changes, especially OpenMP 6.0 spelling `declare_mapper` and 5.2 iterator admission. Also shows the semantic rule that only the mapper variable may appear in mapper map clauses.
