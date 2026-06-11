# Research: sources/llvm-project/clang/test/OpenMP/parallel_num_threads_messages.cpp

Source group: `group-005905-b293c461b053`
Grouped report: `Docs/researches/groups/group-005905-b293c461b053_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_num_threads_messages.cpp`
- Purpose: diagnostics test for `num_threads(...)` parsing and semantics, plus OpenMP 6.0 `strict:` modifier syntax.
- Important symbols/configuration: template `tmain<T,S,N>` and `main` cover missing parentheses, empty expressions, non-integral expressions, duplicate clauses, invalid identifiers/types, macro substitution via `redef_num_threads`, and versioned `OMP60` strict-mode forms.
- Dependencies: parser/sema only under both OpenMP modes; `OMP60` expected prefixes split legacy behavior from 6.0-only syntax.
- Integration role: validates base `num_threads` requirements and the grammar for `num_threads(strict: expr)`, including unknown modifiers, missing colon, invalid values, and mixing strict/non-strict clause duplicates.
- Risks: diagnostic details for malformed modifier syntax are easy to perturb with parser changes. The macro wrapper case also relies on token-preserving clause parsing.
- Study notes: pair this with the codegen test; this file defines what is syntactically/legal input, while the codegen file proves what runtime calls valid forms produce.
