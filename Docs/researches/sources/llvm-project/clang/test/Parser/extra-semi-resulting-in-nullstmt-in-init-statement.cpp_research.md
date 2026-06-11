# Research: sources/llvm-project/clang/test/Parser/extra-semi-resulting-in-nullstmt-in-init-statement.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/extra-semi-resulting-in-nullstmt-in-init-statement.cpp`
- Purpose: warns on empty init-statements introduced by stray semicolons in `if`, `switch`, and range-for init positions.
- Key details: covers raw `;`, empty macro expansions, macros that expand to `;`, passthrough macros, and fix-it verification via rewriting `%t`. Regular `for (;;)` is explicitly exempt.
- Integration/risk/study notes: parser must distinguish intentional loop grammar from accidental null init-statements and respect macro-origin suppression rules.
