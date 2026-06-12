# Research: sources/llvm-project/lld/include/lld/Common/BPSectionOrdererBase.inc

## Purpose
Implements the shared CRTP balanced-partitioning section orderer used to optimize layout for startup locality and compressed size.

## Important APIs/Data Structures
`BPOrdererTraits`, `BPOrderer<D>::computeOrder`, helper `getUnsForCompression`, `BPFunctionNode` utility-node lists, duplicate-section maps, profile reader state, compression groups, and returned `DenseMap<const Section *, int>` priorities are the main structures.

## Control Flow
`computeOrder` indexes sections, optionally reads temporal profile traces, maps root symbols to startup utility nodes, groups sections by compression globs or legacy code/data buckets, builds utility nodes from section hashes, runs LLVM `BalancedPartitioning`, emits optional verbose metrics, and returns negative-to-zero priorities preserving the computed order.

## Dependencies
Depends on the public BP spec header, LLD error/util helpers, LLVM cached strings, DenseMap/MapVector/SetVector, InstrProfReader, BalancedPartitioning, TimeProfiler, VFS, and backend-provided trait methods.

## Integration Points
Included into backend `.cpp` files that specialize section and symbol access for ELF or other ports. It feeds section priority maps into layout sorting.

## Risks
Profile symbol name normalization, duplicate detection, and glob winner rules are behavior-sensitive. CRTP trait omissions surface as compile failures; semantic mismatches surface as poor or unstable ordering.

## Test/Build Signals
Balanced-partitioning option tests, profile-guided layout tests, verbose diagnostics checks, and full backend builds validate this implementation.
