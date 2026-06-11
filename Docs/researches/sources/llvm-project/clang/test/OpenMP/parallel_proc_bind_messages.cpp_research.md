# Research: sources/llvm-project/clang/test/OpenMP/parallel_proc_bind_messages.cpp

Source group: `group-005905-b293c461b053`
Grouped report: `Docs/researches/groups/group-005905-b293c461b053_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_proc_bind_messages.cpp`
- Purpose: diagnostics coverage for `proc_bind(...)` on `parallel`, including OpenMP 5.1’s `primary`.
- Important symbols/configuration: versioned `expected` groups `lt50`, `ge50`, `lt51`, `ge51` distinguish accepted keywords and message text. Tests missing parentheses, duplicate clauses, invalid identifiers, and `primary` acceptance only in 5.1+.
- Dependencies: parser/sema only under `-fopenmp` and `-fopenmp-simd`.
- Integration role: pins the accepted keyword set for `proc_bind` across spec versions and ensures duplicate-clause rejection.
- Risks: almost entirely diagnostic-text-sensitive. Version matrix means a spec-policy change will require coordinated edits to multiple RUN lines and expectations.
- Study notes: pair with `parallel_proc_bind_primary_codegen.cpp`; this file establishes when `primary` is legal, while the codegen file proves how it lowers.
