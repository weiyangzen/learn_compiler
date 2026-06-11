# Research: sources/llvm-project/clang/lib/Format/NumericLiteralInfo.h

Source group: `group-004910-b8d072137b44`
Grouped report: `Docs/researches/groups/group-004910-b8d072137b44_research.md`

## `sources/llvm-project/clang/lib/Format/NumericLiteralInfo.h`
Purpose: declares the numeric-literal structure helper.

Important symbols/configuration:
- `NumericLiteralInfo` stores component positions, defaulting to `StringRef::npos`.
- Constructor accepts literal text and optional separator char.

Dependencies:
- LLVM `StringRef`.

Integration role:
- Shared data structure for numeric literal fixer passes.

Risks:
- Public mutable fields mean callers rely on constructor invariants rather than encapsulation.

Study notes:
- Header is straightforward; semantics come from the constructor implementation.
