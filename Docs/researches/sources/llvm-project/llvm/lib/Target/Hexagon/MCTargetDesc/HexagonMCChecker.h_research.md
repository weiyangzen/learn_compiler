# Research: sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCChecker.h

Source group: `group-006517-650586a56eff`
Grouped report: `Docs/researches/groups/group-006517-650586a56eff_research.md`

## `sources/llvm-project/llvm/lib/Target/Hexagon/MCTargetDesc/HexagonMCChecker.h`
Declares the bundle-checking API and its tracked state: predicate-conditioned defs, soft defs, tmp defs, late predicates, uses, read-only registers, and reverse vector-pair tracking. This header is useful for understanding checker responsibilities and invariants; it also shows that the checker is reused with different `MCSubtargetInfo`, so behavior is intentionally target-feature dependent.
