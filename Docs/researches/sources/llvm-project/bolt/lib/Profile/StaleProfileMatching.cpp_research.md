# Research: sources/llvm-project/bolt/lib/Profile/StaleProfileMatching.cpp

## Purpose
`StaleProfileMatching.cpp` implements BOLT's stale profile recovery. It matches YAML profile blocks from an older or different binary revision to the current CFG using block hashes, call hashes, optional pseudo probes, and then uses LLVM's flow-inference algorithm to reconstruct plausible block and edge counts for functions whose exact profile no longer matches.

## Important APIs/Data Structures
`BlendedBlockHash` packs offset, opcode hash, instruction hash, predecessor hash, and successor hash into one `uint64_t` stored in profiles. `StaleMatcher` indexes current `FlowBlock`s by opcode hash, call hash, and pseudo probe pointer and returns match methods such as exact hash, exact/loose pseudo-probe match, opcode match, or call match. The file builds and mutates `FlowFunction`, `FlowBlock`, and `FlowJump` from `SampleProfileInference`. It also defines `ProfileBlockMatchMap`, `matchBlocks`, `transferEdgeWeights`, `setBlockWeights`, `preprocessUnreachableBlocks`, `applyInference`, and `assignProfile`. Publicly visible implementations include `BinaryFunction::computeBlockHashes` and `YAMLProfileReader::inferStaleProfile`.

## Control Flow
`BinaryFunction::computeBlockHashes` computes per-basic-block instruction, opcode, predecessor, and successor hashes using the selected hash function. `inferStaleProfile` verifies CFG availability, recomputes block hashes, creates a layout-ordered `FlowFunction`, then calls `matchWeights`. Matching initializes a `StaleMatcher`, first tries strict hash matches, then pseudo-probe matches, then loose call/opcode matches, and records match statistics in `BinaryContext::Stats`. Edge counts from matched YAML successor records are transferred into matching flow jumps; block weights are inferred from incoming and outgoing matched counts. The flow graph is preprocessed to mark blocks without source-to-exit paths unlikely, inference eligibility is checked, `applyFlowInference` runs with command-line-tuned costs, and `assignProfile` writes inferred block counts, branch counts, landing-pad counts, call annotations, and function execution counts back to the `BinaryFunction`.

## Dependencies
The implementation depends on BOLT hash utilities, `YAMLProfileReader`, `BinaryFunction`, `BinaryBasicBlock`, pseudo-probe metadata from LLVM MC, `llvm/Transforms/Utils/SampleProfileInference.h`, LLVM `Bitfields`, hashing, `xxhash`, timers, command-line options, and BOLT profile statistics. It also relies on YAML profile structures for block hashes, successors, call sites, pseudo probes, and inline-tree matching.

## Integration Points
The main integration point is `YAMLProfileReader::parseFunctionProfile`: when normal YAML profile application detects mismatched functions and `-infer-stale-profile` is enabled, it calls `inferStaleProfile`. `YAMLProfileWriter` must emit compatible block hashes and optional pseudo-probe information; changing hash layout or mixer behavior affects on-disk profile compatibility. The inferred counts feed the same BOLT optimization passes as exact profiles by marking functions profiled and inferred.

## Risks
The packed hash format and `hash_16_bytes` mixer are persistent profile-format details and should not change without versioning. Loose matching can misattribute hotness when opcode hashes collide or when CFG shape changes significantly. Pseudo-probe matching depends on decoded inline trees and profile hash consistency. Flow inference is skipped for oversized functions, insufficient match ratios, or malformed flow graphs; changing thresholds affects coverage and correctness. `assignProfile` overwrites existing counts and redistributes indirect-call counts conservatively, which can hide uncertainty.

## Test/Build Signals
Validation should cover exact block-hash matching, opcode/call fallback matching, pseudo-probe matching, stale CFGs with inserted/deleted blocks, unreachable regions, landing pads, indirect calls, conditional tail calls, and threshold-based inference skips. Useful runtime signals are stale match statistics, inferred-profile flags, and warnings from YAML profile mismatch handling. Build signal is successful linkage against LLVM profile-inference utilities and pseudo-probe APIs.
