# Research: sources/llvm-project/bolt/lib/Profile/YAMLProfileWriter.cpp

## Purpose
`YAMLProfileWriter.cpp` serializes BOLT's in-memory profile data into the YAML profile format. It writes header metadata, function and block hashes, execution counts, edge counts, call-site counts, optional pseudo-probe inline-tree descriptors, and event names for later consumption by `YAMLProfileReader`.

## Important APIs/Data Structures
The main class is `YAMLProfileWriter`. Key helpers are `setCSIDestination`, `collectInlineTree`, `convertPseudoProbeDesc`, `BlockProbeCtx::addBlockProbe`, `BlockProbeCtx::finalize`, `convertBFInlineTree`, `convert`, and `writeProfile`. Important YAML structures include `yaml::bolt::BinaryProfile`, `BinaryFunctionProfile`, `BinaryBasicBlockProfile`, `CallSiteInfo`, `SuccessorInfo`, `ProfilePseudoProbeDesc`, `InlineTreeNode`, and `PseudoProbeInfo`. `InlineTreeDesc` maps GUIDs and function hashes to compact profile indices.

## Control Flow
`writeProfile` opens the output file, fills profile header fields from `BinaryContext`, `RewriteInstance`, build ID, profile reader origin, DFS-order option, default hash function, event names, and consistent profile flags. If pseudo-probe writing is enabled and a decoder exists, it writes global pseudo-probe descriptors. It then iterates profiled functions, skips invalid untrusted profiles, converts each function, and emits the final YAML document. `convert` computes function and block hashes, records metadata, chooses DFS or layout order, serializes no-LBR event counts or LBR execution counts, gathers call-site annotations, serializes successor counts and mispredictions, attaches pseudo-probe block/call metadata, and skips cold non-entry blocks without useful profile data. `setCSIDestination` resolves direct or translated callees and secondary entry discriminators.

## Dependencies
The writer depends on BOLT core function/block models, `BoltAddressTranslation`, `DataAggregator` naming, `ProfileReaderBase`, `RewriteInstance`, command-line options, LLVM pseudo-probe decoding, YAML output, filesystem streams, and instruction annotations such as `CallProfile`, `Count`, `CTCTakenCount`, and `CTCMispredCount`.

## Integration Points
The produced YAML is read by `YAMLProfileReader.cpp` and is also used by stale profile matching through function hashes, block hashes, call-site destination IDs, successor indices, and pseudo-probe metadata. It integrates with BOLT rewrite output by receiving the `RewriteInstance`, current profile reader, binary build ID, and optional address translation for BOLTed input binaries.

## Risks
YAML compatibility depends on stable hash computation and field semantics. The file assumes profile flags are consistent across profiled functions. Skipping invalid untrusted profiles changes output coverage. Destination resolution can be affected by BAT translation and secondary entry point lookup. Pseudo-probe output uses compact delta/index encodings and merges identical block-probe vectors, so reader and writer changes must stay synchronized. Sorting call targets is needed for deterministic output and matching behavior.

## Test/Build Signals
Tests should verify round-tripping with `YAMLProfileReader`, no-LBR and LBR output, direct and indirect call-site serialization, conditional tail-call annotations, successor counts, DFS versus layout profile order, skipped cold blocks, build-id/header metadata, event names, BAT-translated destinations, secondary entry discriminators, and pseudo-probe descriptors. Build signal is successful linkage with profile, rewrite, pseudo-probe, and YAML support components.
