# Research: sources/llvm-project/bolt/include/bolt/Profile/BoltAddressTranslation.h

## Purpose
Defines BOLT Address Translation (BAT), which maps addresses collected from an already-BOLTed binary back to original input-binary addresses for profile reuse. It also stores basic-block hashes and layout metadata.

## Important APIs/Data Structures
`BoltAddressTranslation` uses `MapTy` multimap entries from output offsets to input offsets with a branch-entry bit. It stores maps by function output address, hot functions, cold-part parent links, reverse maps, secondary entry points, and nested `BBHashMapTy`/`FuncHashesTy` for function and block hashes.

## Control Flow
BOLT writes translation maps for reordered functions into a dedicated ELF section. Perf2bolt or profile readers parse the section, translate sample offsets by locating the greatest map key not exceeding the output offset, and infer fallthroughs between LBR entries using stored basic-block layout keys.

## Dependencies
Depends on LLVM `DataExtractor`, object `ELFObjectFileBase`, BOLT `BinaryContext`, `BinaryFunction`, `BinaryBasicBlock`, symbols, and raw output streams.

## Integration Points
Used by `DataAggregator` for profiles collected on BOLTed binaries, by YAML/BAT metadata dumping, and by symbol translation for secondary entry points and cold fragments.

## Risks
The map intentionally omits instructions that cannot appear in LBR, so translating non-control-flow samples needs care. The high bit encodes branch entries, making field width and masking correctness important. Reoptimizing BOLTed binaries is explicitly unsupported.

## Test/Build Signals
Signals include a serialized BAT section, successful `parse()`/`dump()`, correct `translate()` answers for branch sources and targets, and valid fallthrough reconstruction for LBR traces.
