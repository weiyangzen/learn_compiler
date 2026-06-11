# Research: sources/llvm-project/clang/test/OpenMP/parallel_message_messages.cpp

Source group: `group-005905-b293c461b053`
Grouped report: `Docs/researches/groups/group-005905-b293c461b053_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_message_messages.cpp`
- Purpose: diagnostics/acceptance test for the OpenMP 6.0 `message(...)` clause on `parallel`.
- Important symbols/configuration: template `tmain` covers literals, macros, raw/wide/UTF-8 strings, variables of pointer/array type, non-string expressions, missing parentheses, multiple arguments, duplicate clauses, and interaction with other clauses like `num_threads(2)`.
- Dependencies: `-verify` under `-fopenmp` and `-fopenmp-simd` with `-fopenmp-version=60`. No codegen checks.
- Integration role: validates that Clang accepts a wide range of string-literal forms, warns-and-ignores non-string expressions, and rejects malformed syntax or duplicate `message` clauses.
- Risks: the accepted behavior for non-literal string expressions is nuanced here: `argv[0]`, `str1`, `str2`, etc. are accepted in `main`, while some template-dependent expressions warn before instantiation. This makes the test sensitive to when semantic classification happens.
- Study notes: this file is mostly parser/sema policy for a new clause; compare it with `parallel_num_threads_codegen.cpp`, where `message` is attached to `num_threads(strict: ...)` and reaches runtime codegen.
