# Research: sources/llvm-project/llvm/lib/Support/regengine.inc

Source group: `group-006394-1ade942e6c30`
Grouped report: `Docs/researches/groups/group-006394-1ade942e6c30_research.md`

## `sources/llvm-project/llvm/lib/Support/regengine.inc`
- Purpose: shared regex execution engine template, included twice by `regexec.c` to instantiate small-bitset and large-array state machines.
- Important symbols/config: `struct match` holds runtime state; `matcher` drives matching; `fast` finds a candidate end quickly, `slow` refines exact endpoints, `dissect` reconstructs submatches for non-backref regexes, `backref` handles recursive backreference matching, and `step` advances NFA states through strip opcodes.
- Dependencies/integration: relies on macro-supplied state representation (`STATESETUP`, `FWD`, `BACK`, `ISSET`, etc.) and on `re_guts->strip`, character sets, anchors, and `must` prefilter produced by compilation.
- Risks/study notes: backreference handling is recursive and potentially expensive; `MAX_RECURSION` only guards zero-length backref recursion, not general pathological backtracking; `step_back` is a heuristic optimizer that assumes leading fixed `OCHAR` patterns when possible; anchors/word-boundaries are simulated with synthetic non-character codes (`BOL`, `EOL`, `BOW`, `EOW`).
