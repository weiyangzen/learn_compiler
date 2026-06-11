# Research: sources/llvm-project/clang/lib/Basic/BuiltinTargetFeatures.h

Source group: `group-004850-8a4d83f79201`
Grouped report: `Docs/researches/groups/group-004850-8a4d83f79201_research.md`

## `sources/llvm-project/clang/lib/Basic/BuiltinTargetFeatures.h`
Header-only parser/evaluator for builtin required-feature expressions.

Important symbols:
- `clang::Builtin::TargetFeatures` evaluates feature expressions over a `StringMap<bool>` of caller features.
- Supports conjunction `,`, disjunction `|`, and parentheses, with `,` binding tighter than `|`.
- `getAndFeatures` parses one OR-segment at a time; `hasRequiredFeatures` iterates until a satisfied segment is found.

Dependencies/integration:
- Used by builtin feature gating in `Builtins.cpp`.
- Pure string-based evaluator; feature names are looked up directly in `CallerFeatureMap`.

Risks/study notes:
- Assumes no spaces and balanced parentheses; malformed input hits assertions.
- Parsing is simple but hand-rolled, so edge-case maintenance matters.
