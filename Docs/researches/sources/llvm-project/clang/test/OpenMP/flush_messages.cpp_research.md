# Research: sources/llvm-project/clang/test/OpenMP/flush_messages.cpp

Source group: `group-005867-c8158abc542a`
Grouped report: `Docs/researches/groups/group-005867-c8158abc542a_research.md`

## `sources/llvm-project/clang/test/OpenMP/flush_messages.cpp`
- Purpose: diagnostic test for `omp flush` syntax, placement, list parsing, and memory-order restrictions across OpenMP 4.5 and 5.1.
- Important symbols/configuration: templated `tmain<T>()`, `main`, invalid clauses (`allocate`, `untied`), malformed lists, immediate-substatement errors, and versioned checks for `acq_rel/acquire/release`.
- Dependencies: OpenMP clause parser, statement-context validation, and version-gated flush memory-order support.
- Integration role: codifies the transition from older flush semantics to newer memory-order clause support, including the rule that memory-order flush with `acq_rel` cannot also carry a flush list.
- Risks: parser recovery changes can alter the cascade of warnings/errors. The version split is dense and easy to regress.
- Study notes: compare this with `flush_ast_print.cpp` to see which spellings are accepted versus merely printable.
