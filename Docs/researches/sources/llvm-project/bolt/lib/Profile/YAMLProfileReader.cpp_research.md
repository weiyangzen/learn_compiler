# Research: sources/llvm-project/bolt/lib/Profile/YAMLProfileReader.cpp

## Purpose
`YAMLProfileReader.cpp` deserializes BOLT YAML profiles and applies them to the current binary. It supports exact name/hash matching, LTO common-name matching, function-hash matching, call-graph matching, name-similarity matching, optional pseudo-probe matching support for stale inference, and basic-sample versus LBR branch profile application.

## Important APIs/Data Structures
The main class is `YAMLProfileReader`. It maintains `YamlBP`, `ProfileBFs`, `ProfileFunctionNames`, `YamlProfileToFunction`, `IdToYamLBF`, LTO common-name maps, profile-use sets, pseudo-probe inline tree maps, and per-function `ProbeMatchSpec` vectors. `CallGraphMatcher` builds adjacency maps for current binary functions and YAML-profile functions and indexes binary functions by neighbor hash. Important methods include `isYAML`, `buildNameMaps`, `preprocessProfile`, `readProfile`, `parseFunctionProfile`, `profileMatches`, `mayHaveProfileData`, all `matchWith...` variants, `InlineTreeNodeMapTy::matchInlineTrees`, and `usesEvent`.

## Control Flow
`preprocessProfile` reads the YAML buffer, allows unknown keys, checks version and single-event constraints, builds name maps, and tentatively installs execution counts for directly name-matched functions. `readProfile` prints hash-function information, computes current function hashes as needed, builds top-level pseudo-probe roots, maps YAML function IDs, then performs matching passes in order: exact name, function hash, LTO common name, call graph, name similarity, pseudo-probe support, and unused exact-name stale fallback. Finally it parses each matched function profile and records unused profile count. `parseFunctionProfile` sets function counts, validates function hash and block count, selects DFS or layout order, applies basic-sample counts or LBR block/edge/call-site data, tracks mismatched blocks/calls/edges, optionally invokes stale profile inference, and marks successfully matched profiles.

## Dependencies
The file depends on BOLT `BinaryContext`, `BinaryFunction`, `BinaryBasicBlock`, `MCPlusBuilder` annotations, profile YAML mappings, name resolution utilities, LTO common-name helpers, pseudo-probe MC structures, demangling, edit distance, command-line options, and the stale matching implementation via `inferStaleProfile`.

## Integration Points
This reader is the YAML counterpart to `YAMLProfileWriter.cpp`. It feeds the same in-memory profile state consumed by BOLT optimization passes: function execution counts, basic block counts, branch counts, misprediction counts, `CallProfile`, conditional tail-call annotations, direct call counts, and all-call-site summaries. It also supplies stale matching with `IdToYamLBF` and pseudo-probe match specs. Lite mode can mark unmatched functions ignored when broader matching modes are used.

## Risks
Matching order matters: earlier matches mark profiles and functions used, which can prevent later strategies from considering them. Hash ignoring, stale inference, function-hash matching, and call-graph matching can intentionally accept weaker evidence. Call graph neighbor hashes are built from names and may collide or shift under renaming. Name-similarity matching depends on demangling and namespace extraction. Basic-sample normalization depends on event names. Duplicate call annotations are ignored with warnings, so profile quality can degrade without hard failure.

## Test/Build Signals
Tests should cover YAML syntax/version errors, exact hash and block-count mismatch warnings, DFS versus layout order, basic-sample normalization, direct/indirect/conditional-tail-call annotations, successor mismatches with passthrough blocks, LTO common-name matching, function-hash matching, call-graph matching, name-similarity thresholds, pseudo-probe setup, stale inference fallback, and lite-mode ignoring. Build signal is successful compilation with YAML mapping, demangler, pseudo-probe, and stale matching dependencies.
