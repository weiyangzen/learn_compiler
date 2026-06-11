# Research: sources/llvm-project/clang/lib/Format/IntegerLiteralSeparatorFixer.h

Source group: `group-004910-b8d072137b44`
Grouped report: `Docs/researches/groups/group-004910-b8d072137b44_research.md`

## `sources/llvm-project/clang/lib/Format/IntegerLiteralSeparatorFixer.h`
Purpose: declares the integer-literal separator fixer.

Important symbols/configuration:
- `IntegerLiteralSeparatorFixer::process(...)` is the only public API.
- Private helpers `checkSeparator` and `format`.
- Mutable `Separator` member stores active separator character selected by language/style.

Dependencies:
- `TokenAnalyzer.h`.

Integration role:
- Lightweight fixer object used by higher-level formatting pipeline when this style feature is enabled.

Risks:
- Stateful `Separator` means `process()` determines helper behavior; helper use outside that flow would be invalid.

Study notes:
- Header is intentionally minimal; most policy lives in the `.cpp`.
