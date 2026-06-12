# Research: sources/llvm-project/lld/include/lld/Common/BPSectionOrdererBase.h

## Purpose
Declares the common configuration object for balanced-partitioning section ordering with glob-selected compression groups.

## Important APIs/Data Structures
`BPCompressionSortSpec` owns an LLVM `GlobPattern`, original glob string, layout priority, and optional explicit match priority. `create` validates the glob and returns `Expected<BPCompressionSortSpec>`.

## Control Flow
Consumers parse user options into specs, then pass them to the CRTP implementation in the `.inc` file for grouping and ordering decisions.

## Dependencies
Depends on LLVM `StringRef`, `Error`, `GlobPattern`, and C++ `optional`.

## Integration Points
Used by backend-specific section orderers that include `BPSectionOrdererBase.inc` and want common glob semantics.

## Risks
Invalid glob handling must preserve diagnostics. `StringRef` members require the original strings to outlive the spec.

## Test/Build Signals
Build coverage catches API changes; backend tests for balanced partitioning and compression-sort options validate match priority and glob behavior.
