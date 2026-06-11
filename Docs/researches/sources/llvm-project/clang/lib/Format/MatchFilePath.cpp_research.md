# Research: sources/llvm-project/clang/lib/Format/MatchFilePath.cpp

Source group: `group-004910-b8d072137b44`
Grouped report: `Docs/researches/groups/group-004910-b8d072137b44_research.md`

## `sources/llvm-project/clang/lib/Format/MatchFilePath.cpp`
Purpose: implements formatter-local file-path glob matching similar to POSIX `fnmatch`.

Important symbols/configuration:
- `matchFilePath(StringRef Pattern, StringRef FilePath)`.
- Supports:
  - literal chars and escaping with `\`
  - `?`
  - `*`
  - special `**` globstar behavior across path separators
  - bracket classes/ranges with optional `!` negation
- Uses recursion when expanding `*`/`**`.

Dependencies:
- LLVM `StringRef`.

Integration role:
- Utility for style/path filtering logic elsewhere in format subsystem.

Risks:
- Recursive `*` handling can have pathological behavior on adversarial patterns.
- Behavior is intentionally only “similar to” POSIX and codifies a specific `/` separator assumption.
- Escaping and bracket parsing are hand-rolled and may differ from user expectations in corner cases.

Study notes:
- Fast early reject: compares last pattern char to last filepath char when possible.
- `**` only acts as globstar in separator-aligned positions.
