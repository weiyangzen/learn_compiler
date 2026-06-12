# Research: sources/llvm-project/bolt/lib/Profile/BoltAddressTranslation.cpp

## Purpose
This file implements BOLT Address Translation (BAT), the mapping between output binary addresses and original input function/basic-block offsets. BAT lets post-BOLT profiles be translated back to the input layout, supports split cold fragments, and carries function/basic-block hashes for stale-profile matching and YAML generation.

## Important APIs and Data Structures
Major APIs are `write`, `parse`, `dump`, `translate`, `getFallthroughsInTrace`, `enabledFor`, `saveMetadata`, `translateSymbol`, and templated `writeMaps`/`parseMaps`. `writeEntriesForBB` records per-basic-block mappings and branch-entry mappings from local symbols.

Important data structures include `Maps` from function or fragment output address to output-offset/input-offset maps, `ColdPartSource`, `ReverseMap`, `HotFuncs`, `SecondaryEntryPointsMap`, `FuncHashes`, `BBHashMapTy`, and `NumBasicBlocksMap`. Input offsets encode a `BRANCHENTRY` low bit.

## Control Flow
`saveMetadata` runs before output addresses are finalized. It records each eligible function's hash, block hashes, block indices, and block count using input addresses.

`write` iterates binary functions after output addresses exist. It skips ignored or unsuitable functions, records secondary entry points, writes mappings for main-fragment blocks, adds deleted-block mappings when saved block hashes include blocks no longer present, and creates separate maps for split fragments. It then writes hot maps followed by cold maps using delta encoding, ULEB/SLEB values, equal-offset compression, branch-entry bit masks, function hashes, block hashes, and secondary-entry deltas.

`parse` validates the ELF note header and decodes hot then cold maps into the same in-memory structures. `translate` maps an output offset back to an input offset using the nearest preceding map entry, treating branch sources specially. `getFallthroughsInTrace` reconstructs input fallthrough block pairs across a translated output trace.

## Dependencies
The file depends on `BoltAddressTranslation.h`, `BinaryFunction`, `BinaryBasicBlock`, `FunctionLayout`, `BinarySection`, LLVM `DataExtractor`, `APInt`, LEB128 encoding/decoding, and ELF section iteration.

## Integration Points
BAT integrates with binary writing through the `.note.bolt_bat` section name, with profile aggregation through address translation and fallthrough reconstruction, and with YAML profile output through function and basic-block hashes. `translateSymbol` maps possibly cold-fragment or secondary-entry symbols back to parent functions and entry ids.

## Risks
Encoding and decoding must remain exactly symmetric. Cold-fragment maps depend on hot-function ordering and skew encoding. Empty or deleted blocks can share output offsets, and the file deliberately lets later entries overwrite earlier ones, which must match layout assumptions. Branch-entry low-bit encoding can be mishandled if callers forget to shift offsets. Missing `InputOffset` on generated blocks intentionally maps traffic to the previous block, which is useful but imprecise.

## Test and Build Signals
Runtime signals include `BOLT-INFO: Wrote ... BAT maps`, function/basic-block hash counts, and `BOLT-INFO: Parsed ... BAT entries`. Tests should round-trip BAT notes with hot-only and split functions, secondary entry points, branch entries, deleted blocks, equal-offset compression, cold skew encoding, `translate` branch-source behavior, `getFallthroughsInTrace`, and `enabledFor` section detection.
