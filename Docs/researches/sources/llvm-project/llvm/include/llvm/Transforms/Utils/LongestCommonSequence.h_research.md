# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/LongestCommonSequence.h

Source group: `group-006246-7bfbddad1351`
Grouped report: `Docs/researches/groups/group-006246-7bfbddad1351_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/LongestCommonSequence.h`
- Purpose: header-only implementation of Myers diff for longest common subsequence / shortest edit script matching.
- Important symbols/config: templated `longestCommonSequence` over location/function-anchor pairs, caller-supplied match predicate and callback for matched locations.
- Dependencies/integration: pure algorithm over `ArrayRef`/vectors and callbacks; comment says it is used for stale profile fuzzy matching between IR and profile callsite anchors.
- Risks/study notes: header name has a typo (`SEQEUNCE`); implementation stores full trace for backtracking, acceptable here because expected anchor counts are small.
