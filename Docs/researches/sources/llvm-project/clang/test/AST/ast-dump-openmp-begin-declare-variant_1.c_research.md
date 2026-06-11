# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_1.c

Source group: `group-005018-3e5835c8c185`
Grouped report: `Docs/researches/groups/group-005018-3e5835c8c185_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-begin-declare-variant_1.c`
- **Purpose:** Verifies that inactive guarded variant regions can be skipped entirely, including regions containing unparsable text, while visible base functions still parse and dump correctly.
- **Important symbols/config:** Uses `match(device={kind(gpu)})` and a second `match(device={kind(fpga)})` block containing raw text `This text is never parsed!`; checks only base `also_before`, base `also_after`, and `test`.
- **Dependencies/integration:** Depends on OpenMP conditional parsing behavior for inactive variant scopes.
- **Risks/study notes:** Important parser-safety regression: inactive regions must not leak AST nodes or syntax errors. Good evidence that guarded variant scopes can suppress parsing, not just suppress selection.
