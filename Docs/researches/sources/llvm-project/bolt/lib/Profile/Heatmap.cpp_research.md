# Research: sources/llvm-project/bolt/lib/Profile/Heatmap.cpp

## Purpose
`Heatmap.cpp` implements address hotness aggregation and reporting for BOLT profiles. It maps sampled address ranges into fixed-size buckets, prints a colored textual heatmap, emits a cumulative distribution report, computes per-section hotness/utilization, and can resize buckets after data has been accumulated.

## Important APIs/Data Structures
The central type is `Heatmap`, whose `Map` associates bucket numbers with counts. It also uses `BucketSize`, `TextSections`, `HotStart`, `HotEnd`, `MaxAddress`, and `NumSkippedRanges`. Public methods implemented here include `registerAddressRange`, `print`, `printCDF`, `printSectionHotness`, and `resizeBucket`. `SectionNameAndRange`, `AddressRange`, `StringMap<uint64_t>`, and `raw_fd_ostream` are the key supporting structures.

## Control Flow
`registerAddressRange` rejects ignored, inverted, or unusually large ranges, then adds the supplied count to every bucket touched by the range. `print(StringRef)` opens an output file and delegates to `print(raw_ostream &)`. The stream printer computes the maximum bucket count, derives logarithmic-ish color ranges, emits a legend and optional section mapping, prints address headers, fills gaps between active buckets, and renders each bucket with a section letter or generic `o`. `printCDF` sorts bucket counts descending and emits bucket count, cumulative size in KB, and cumulative hotness percentage. `printSectionHotness` walks sorted buckets and text sections together, accumulates per-section sample counts and bucket utilization, includes an optional synthetic hot-text range, and writes CSV-like rows plus an unmapped row when needed. `resizeBucket` rebuilds the map at a new bucket size by folding old buckets into new indices.

## Dependencies
The file depends on `bolt/Profile/Heatmap.h`, command-line options from `bolt/Utils/CommandLineOpts.h`, LLVM `AddressRanges`, `StringMap`, `format`, `formatv`, `alignTo`, raw streams, and filesystem output. It also reads global options such as bucket layout, section mapping output, and verbosity.

## Integration Points
Heatmap output is consumed as a diagnostic/reporting artifact for profile distribution and code layout analysis. Text-section ranges are provided by surrounding BOLT profile or binary context code; hot-text ranges allow comparison against a selected hot partition. File-writing wrappers integrate with command-line output options, while the raw stream overloads allow tests or callers to capture output directly.

## Risks
`printCDF` and `printSectionHotness` assert that total bucket counts are nonzero, so callers must avoid invoking them on an empty map. Section attribution maps a bucket to the first overlapping section and relies on `TextSections` being ordered. Very large gaps are compressed differently from small gaps, so textual output is intentionally lossy. Color state is managed manually and may be terminal-dependent. `resizeBucket` assumes the new size is valid and nonzero.

## Test/Build Signals
Tests should exercise range registration across one and multiple buckets, invalid/skipped ranges, output for 32-bit and 64-bit address widths, gap filling, CDF ordering, section hotness with mapped and unmapped buckets, synthetic hot-text accounting, and bucket resizing. Build signal is successful compilation with LLVM support formatting and stream APIs.
