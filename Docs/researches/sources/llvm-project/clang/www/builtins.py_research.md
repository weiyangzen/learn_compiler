# Research: sources/llvm-project/clang/www/builtins.py

Source group: `group-006138-49acd5dd3ba0`
Grouped report: `Docs/researches/groups/group-006138-49acd5dd3ba0_research.md`

## `sources/llvm-project/clang/www/builtins.py`
- Purpose: in-place source rewriting script that replaces many x86 builtin spellings (`__builtin_ia32_*`) with Intel intrinsic names (`_mm_*`) when Clang does not implement the builtin directly.
- Important symbols/configuration: `repl_map` is the core mapping table; `unhandled` lists ambiguous cases that only emit diagnostics; `report_repl()` and `report_cant()` print filename/line-number messages to `stderr`. Processing uses `fileinput.input(inplace=1)` and writes transformed lines to `stdout`.
- Dependencies / integration: pure Python stdlib (`sys`, `fileinput`). It is a repo utility script rather than website runtime code, and it operates by textual substitution on files passed via CLI/stdin semantics.
- Risks / study notes: replacement is substring-based, not token-aware, so it can alter comments/strings or partial matches. `err` is never updated, so “too many replacements” cases do not cause a failing exit status. Because edits are in-place, misuse can overwrite files directly. The script is best understood as a bulk migration helper, not a robust parser-driven refactoring tool.
