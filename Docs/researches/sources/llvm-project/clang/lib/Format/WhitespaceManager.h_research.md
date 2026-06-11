# Research: sources/llvm-project/clang/lib/Format/WhitespaceManager.h

Source group: `group-004914-6573adb3f50f`
Grouped report: `Docs/researches/groups/group-004914-6573adb3f50f_research.md`

## `sources/llvm-project/clang/lib/Format/WhitespaceManager.h`
Purpose: declares the whitespace/replacement manager used after token formatting decisions are made.

Important symbols/configuration:
- Public API: `replaceWhitespace`, `addUntouchableToken`, `replaceWhitespaceInToken`, `addReplacement`, `generateReplacements`, and CRLF detection.
- `struct Change` stores per-token or in-token whitespace edits plus derived alignment metadata such as `TokenLength`, `PreviousEndOfTokenColumn`, and `ConditionalsLevel`.
- Private helpers cover all major alignment families and array-initializer cell analysis (`CellDescription`, `CellDescriptions`).

Dependencies:
- Depends on `TokenAnnotator.h`, `SourceManager`, and formatter style/token types.

Integration role:
- Defines the contract that every token must be registered exactly once as replaceable or untouchable; that invariant lets later alignment operate globally and safely.

Risks:
- API contract is strict; missing a token or double-registering would corrupt alignment/replacement generation.
- Negative `Spaces` inside comments is explicitly supported, so callers must understand that semantics.

Study notes:
- The `Change` struct is the conceptual model for the `.cpp`.
- The header comments clearly describe invariants and are worth reading before the implementation.
