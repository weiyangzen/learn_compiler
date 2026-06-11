# Research: sources/llvm-project/clang/test/OpenMP/groupprivate_messages.cpp

Source group: `group-005873-fee7c089cb14`
Grouped report: `Docs/researches/groups/group-005873-fee7c089cb14_research.md`

## `sources/llvm-project/clang/test/OpenMP/groupprivate_messages.cpp`
Purpose: negative tests for `groupprivate` syntax and semantics.

Important symbols/configuration: covers malformed clauses, extra-token recovery, undeclared names, member expressions/non-identifiers, incomplete types, reference types, class-scope misuse, namespace ambiguity, initialized `const` variables, nonstatic functions/locals, scope-placement rules, “must precede all references,” and illegal placement as an immediate substatement. The file also checks scope-sensitive handling of static data members and anonymous-namespace collisions.

Dependencies/integration role: exercises parser + declaration-context rules for the new directive, with `-emit-llvm` to ensure semantic acceptance is sufficient for codegen.

Risks/study notes: heavily scope-dependent. The most important semantic theme is that `groupprivate` behaves like a declaration-associated directive with strict placement and storage-duration constraints.
