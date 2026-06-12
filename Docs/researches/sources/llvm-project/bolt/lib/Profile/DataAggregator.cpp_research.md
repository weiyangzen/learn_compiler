# Research: sources/llvm-project/bolt/lib/Profile/DataAggregator.cpp

## Purpose
This file implements `DataAggregator`, the perf profile ingestion and aggregation pipeline used by BOLT. It launches or reads `perf script` outputs, validates build IDs and memory maps, parses branch/basic/memory samples, maps sampled addresses to BOLT functions, aggregates profile records, emits fdata or BAT YAML profiles, and can generate heatmaps or perf-text bundles.

## Important APIs and Data Structures
The pipeline entry points are `start`, `preprocessProfile`, `readProfile`, `parsePerfData`, `processProfile`, and `abort`. Parsing APIs include `parseBranchEvents`, `parseBasicEvents`, `parseMemEvents`, `parseMMapEvents`, `parseTaskEvents`, `parsePreAggregatedLBRSamples`, and many line-level parsers such as `parseLBREntry`, `parseBranchSample`, `parseBasicSample`, `parseMemSample`, and `parseAggregatedLBREntry`.

Important data structures include `Trace`, `TakenBranchInfo`, `LBREntry`, `PerfBranchSample`, `PerfBasicSample`, `PerfMemSample`, `MMapInfo`, `ForkInfo`, `TraceMap`, `Traces`, `BasicSamples`, `MemSamples`, `BinaryMMapInfo`, `NamesToBranches`, `NamesToBasicSamples`, `NamesToMemEvents`, `EventNames`, and the optional BAT translator inherited from `DataReader` behavior.

## Control Flow
`start` determines the input mode. It skips perf subprocesses for pre-aggregated or preprocessed text input, otherwise finds `perf` and launches jobs for branch or basic events, optional memory events, mmap events, task events, and build-id listing. `generatePerfTextData` can wait for those jobs and merge their outputs into a `PERFTEXT` container.

`preprocessProfile` sets the active `BinaryContext`, chooses generated perf text, pre-aggregated parsing, or live perf-data parsing, sorts traces, optionally imputes fallthroughs, and optionally builds a heatmap. `parsePerfData` validates build IDs, parses mmap/task events, filters PID mappings, parses branch or basic events, and parses memory events if available.

`processProfile` selects branch or basic processing, processes memory samples, marks functions as profiled, sorts aggregated records, and releases intermediate sample storage. Branch processing records direct branches, inter-function calls/entries, and fallthrough traces. Basic processing records sample counts by function offset. Memory processing resolves PC and memory addresses to function/data locations.

## Dependencies
The file depends on `DataAggregator.h`, `BinaryContext`, `BinaryFunction`, `BinaryPasses`, `BoltAddressTranslation`, `Heatmap`, `YAMLProfileWriter`, command-line options, LLVM filesystem/process/program utilities, regex, timers, memory buffers, and raw streams.

## Integration Points
`DataAggregator` feeds `DataReader::readProfile` by populating branch, basic, and memory profile containers. It integrates with BAT for translating bolted output addresses back to input offsets and for writing BAT YAML in aggregate-only mode. It also integrates with build-id validation, shared-object mmap base adjustment, pseudo-probe YAML conversion, heatmap generation, and BOLT command-line options such as `-pa`, `-ba`, `-spe`, `-itrace`, `-parse-mem-profile`, `-pid`, `-generate-perf-script`, and `-time-aggr`.

## Risks
The parser is tightly coupled to `perf script` textual formats; format drift can break parsing. Address normalization depends on accurate mmap and fork/exec processing, especially for shared objects and PID filtering. Build-id mismatches are fatal unless ignored. BAT mode changes address translation and YAML output behavior, so missing BAT data can produce stale or invalid profiles. LBR traces can mismatch disassembled CFGs; the file prints warnings when mismatch or out-of-range ratios are high. Memory-profile filtering may discard heap or stack accesses intentionally.

## Test and Build Signals
Runtime signals include `PERF2BOLT` parse/process logs, build-id match or mismatch messages, branch/basic/memory sample counts, heatmap diagnostics, mismatch-ratio warnings, and aggregate write counts. Tests should cover perf subprocess mode, `-perf-script-events`, pre-aggregated input, `PERFTEXT` generation, branch-stack parsing, basic-event parsing, memory-event filtering, mmap and fork/exec handling, PID filtering, build-id matching and override, BAT translation and BAT YAML output, heatmap-only mode, Arm SPE brstack format, and malformed input diagnostics.
