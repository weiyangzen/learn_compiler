# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerCorpus.h

## Purpose
`FuzzerCorpus.h` defines libFuzzer's in-memory corpus model, including per-input metadata, feature ownership, input selection, reduction bookkeeping, and entropic power scheduling.

## Important APIs and Data Structures
`InputInfo` stores the input bytes, SHA1, execution time, unique feature set, mutation counts, focus-function/DFT metadata, reduction flags, and entropic scheduling state. `EntropicOptions` carries schedule parameters. `InputCorpus` owns `InputInfo *` entries, feature-to-smallest-input maps, SHA1 deduplication, rare-feature frequency state, and a `std::piecewise_constant_distribution` used to choose mutation seeds.

## Control Flow
`AddToCorpus` asserts a nonempty unit, records metadata, computes SHA1, optionally attaches focus-function DFT, and marks the selection distribution stale. `AddFeature` updates the smallest input for a feature, may evict now-featureless inputs, and adds rare features when entropic scheduling is enabled. `UpdateCorpusDistribution` recomputes weights from entropic energy when possible and otherwise falls back to a vanilla score based on feature count, index, and focus-function bonus. `ChooseUnitToMutate` samples from that distribution.

## Dependencies
It depends on `FuzzerDataFlowTrace.h`, `FuzzerDefs.h`, `FuzzerIO.h`, `FuzzerRandom.h`, `FuzzerSHA1.h`, `FuzzerTracePC.h`, and standard containers/random utilities. File deletion depends on `RemoveFile` and output-corpus path construction from `FuzzerIO`.

## Integration Points
The main `Fuzzer` loop adds interesting inputs, updates feature frequencies from `TracePC`, chooses inputs for mutation/crossover, replaces reduced inputs, and writes or deletes output corpus files through this class. Data-flow focus mode uses `DataFlowTrace` to attach per-input focus traces.

## Risks
The feature table is fixed at `1 << 21`, so feature IDs are modulo-mapped and can collide. `InputInfo` objects are raw pointers owned by `InputCorpus`, requiring disciplined lifetime handling. Entropic scheduling uses sparse updates and approximate rare-feature state, so stale weights are expected between refreshes. `AddRareFeature` mutates a bitset and frequency arrays where index mistakes could distort scheduling.

## Test and Build Signals
Signals include corpus deduplication by SHA1, stable feature ownership after shrinking, correct eviction of featureless reducible inputs, expected mutation seed bias under vanilla and entropic schedules, and fuzzer stats showing corpus size/features changing consistently during runs.
