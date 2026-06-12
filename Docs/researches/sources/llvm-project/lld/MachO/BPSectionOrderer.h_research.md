# Research: sources/llvm-project/lld/MachO/BPSectionOrderer.h

## Purpose
Declares the Mach-O entry point for Balanced Partitioning based section ordering. The interface is used to improve startup time and compressed output size by assigning order ranks to input sections.

## Important APIs and Data Structures
The primary API is `runBalancedPartitioning(StringRef profilePath, ArrayRef<BPCompressionSortSpec> compressionSortSpecs, bool forFunctionCompression, bool forDataCompression, bool compressionSortStartupFunctions, bool verbose)`. It returns a `DenseMap<const InputSection *, int>` mapping sections to computed order values. The header forward-declares `InputSection` and includes the common BP sort specification type.

## Control Flow
The header itself has no algorithmic control flow. It documents the expectation that `.subsections_via_symbols` should be used so functions and data have individual reorderable sections. The implementation performs candidate collection and calls the generic BP orderer.

## Dependencies
Includes `lld/Common/BPSectionOrdererBase.h` for `BPCompressionSortSpec` and LLVM `ArrayRef`, `DenseMap`, and `StringRef`. It depends conceptually on Mach-O input-section ownership and profile-driven ordering.

## Integration Points
Driver configuration options for startup and compression sorting feed the arguments. Layout code can use the returned map when assigning section priorities. The API is intentionally narrow so the rest of Mach-O linking does not depend on the concrete BP adapter class.

## Risks
The interface returns raw `InputSection *` keys, so callers must use it before section lifetimes or identity are changed. A missing or stale profile can lead to an empty or low-value ordering map. The documented subsection granularity is important; without it, ordering whole large sections gives weaker startup and compression results.

## Test and Build Signals
The header is compiled through `BPSectionOrderer.cpp` in `lldMachO`. Useful tests exercise `--bp-startup-sort`, `--bp-compression-sort`, per-section compression specs, and cases with and without `.subsections_via_symbols`.
