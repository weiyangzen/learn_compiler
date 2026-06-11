# Research: sources/llvm-project/clang/test/SemaOpenACC/loop-construct-tile-clause.cpp

Source group: `group-006090-fd24929bb608`
Grouped report: `Docs/researches/groups/group-006090-fd24929bb608_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/loop-construct-tile-clause.cpp`
Negative semantic matrix for `tile` clauses. It checks that tile sizes are constant positive integers or `*`, rejects zero/negative constexpr values and non-constexpr conversions, enforces that `loop tile` applies only to `for` loops, diagnoses tile depth exceeding the available tightly-nested loop count, disallows intervening `while`/`do` loops or compute directives before the required inner loops, and forbids multiple `tile` clauses in the same active `device_type` region. It also tests interaction with `collapse`, “largest active tile” selection across `device_type(*)`, and tight-nesting requirements, so this file effectively codifies the structural legality rules for tiled loop nests.
