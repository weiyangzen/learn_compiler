# Research: sources/llvm-project/clang/utils/token-delta.py

Source group: `group-006137-b3ecbf45afc8`
Grouped report: `Docs/researches/groups/group-006137-b3ecbf45afc8_research.md`

## `sources/llvm-project/clang/utils/token-delta.py`
Token-based delta-debugging tool that uses `clang -dump-raw-tokens` to minimize reproducing inputs while preserving a test-program success condition. Important symbols are the generic `DeltaAlgorithm`, token parser `getTokens`, and `TMBDDelta` multi-file reducer; integration role is bug reduction at token granularity. Risks/study notes: it is Python-2-leaning (bytes/text assumptions), `abstract` is a dead placeholder, `form_by_random`-style issues don’t apply here but token reconstruction keeps only token text and discards spacing/flags, which can distort semantics.
