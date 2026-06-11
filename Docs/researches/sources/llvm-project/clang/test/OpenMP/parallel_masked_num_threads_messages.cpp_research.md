# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_num_threads_messages.cpp

Source group: `group-005897-d6dd242b206a`
Grouped report: `Docs/researches/groups/group-005897-d6dd242b206a_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_num_threads_messages.cpp`
Purpose: diagnostics for `num_threads(...)` on `parallel masked`. It checks parsing, type requirements, positivity, duplicate-clause rejection, template-dependent constant evaluation (`N`), and bad expressions involving pointers or invalid identifiers. Integration role: validates one of the runtime-shaping clauses for the combined directive; risk is diagnostic differences around constant-expression evaluation in templates.
