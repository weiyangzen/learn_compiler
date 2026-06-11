# Research: sources/llvm-project/clang/test/Sema/overflow-behavior-keywords-off.c

Source group: `group-006055-c05e045d60a9`
Grouped report: `Docs/researches/groups/group-006055-c05e045d60a9_research.md`

## `sources/llvm-project/clang/test/Sema/overflow-behavior-keywords-off.c`
- Purpose: verifies `__ob_wrap` / `__ob_trap` are parsed but ignored when the experimental feature flag is absent.
- Key symbols: typedefs, variables, pointer qualifiers, params, struct member.
- Integration/risk/study: this is feature-gating behavior; the effective type should collapse back to plain `int`.
