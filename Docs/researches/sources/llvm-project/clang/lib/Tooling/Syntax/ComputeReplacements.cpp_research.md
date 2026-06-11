# Research: sources/llvm-project/clang/lib/Tooling/Syntax/ComputeReplacements.cpp

Source group: `group-005009-8f97c4c16e5b`
Grouped report: `Docs/researches/groups/group-005009-8f97c4c16e5b_research.md`

## `sources/llvm-project/clang/lib/Tooling/Syntax/ComputeReplacements.cpp`
- Purpose: converts an edited syntax tree back into `tooling::Replacements` by diffing original vs synthesized token spans.
- Important symbols: `enumerateTokenSpans()` walks leaf nodes and coalesces contiguous spans with the same `isOriginal()` state; `rangeOfExpanded()` maps expanded-token ranges back to spelled file ranges; `syntax::computeReplacements()` accumulates inserted text and emits replacements/deletions against gaps in the original stream.
- Dependencies: `TokenBufferTokenManager`, syntax tree node metadata (`isOriginal()`), token-to-text/range mapping, and `tooling::Replacement`.
- Integration: downstream of syntax-tree mutations; relies on the tree builder and synthesis code to correctly mark original vs synthesized leaves.
- Risks: assumes expanded-to-spelled mapping exists for replaced ranges; uses `cantFail` when adding replacements; semantics are token-span based rather than AST-aware, so correctness depends on previous tree/token invariants.
- Study notes: the core algorithm is “stream original/synthesized spans in order, buffering synthesized text until the next original span forces emission.”
