# Research: sources/llvm-project/bolt/include/bolt/Profile/Heatmap.h

## Purpose
Defines a heatmap utility for aggregating sample counts by address bucket and printing hotness distributions. It can also report section hotness over known text section ranges.

## Important APIs/Data Structures
`SectionNameAndRange` stores section name and address bounds. `Heatmap` stores bucket size, min/max valid addresses, skipped range count, a bucket-to-count map, text sections, and public `HotStart`/`HotEnd` markers.

## Control Flow
Clients register individual addresses or address ranges. The class ignores out-of-range addresses, buckets counts by `Address / BucketSize`, tracks invalid ranges, can resize/rebucket, and prints raw, CDF, or section-hotness views.

## Dependencies
Depends on LLVM `StringRef`, raw output streams, and standard maps/vectors. It is independent from most BOLT core structures except section range data supplied by callers.

## Integration Points
Used by profile aggregation diagnostics such as LBR heat-map printing. Output files help inspect where samples concentrate across binary text sections.

## Risks
Bucket size strongly affects interpretation. Range registration can skip invalid ranges, and callers must check `getNumInvalidRanges()` to avoid trusting incomplete heatmaps.

## Test/Build Signals
Signals include expected bucket counts for sample addresses, monotonic CDF output, correct section-hotness attribution, and preserved counts after `resizeBucket()`.
