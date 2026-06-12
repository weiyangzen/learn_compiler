# Research: sources/llvm-project/bolt/include/bolt/Profile/DataAggregator.h

## Purpose
Declares perf profile aggregation for perf2bolt. It reads perf.data or pre-aggregated perf text, filters samples for the target binary, converts raw addresses into function-relative profile data, and writes fdata or YAML output.

## Important APIs/Data Structures
`DataAggregator` extends `DataReader`. It defines `LBREntry`, `PerfBranchSample`, `PerfBasicSample`, `PerfMemSample`, `Trace`, `TakenBranchInfo`, perf subprocess bookkeeping, mmap/fork records, trace/basic/mem sample containers, BAT pointer, and build-id/mmap state.

## Control Flow
Construction starts an aggregation job. The aggregator locates perf, launches perf-script jobs, parses build-id/mmap/task/main/mem outputs or pre-aggregated entries, adjusts addresses through mmap and optional BAT, registers branches/traces/basic/mem events, imputes fallthroughs, processes profile into BOLT structures, and writes output files.

## Dependencies
Depends on `DataReader.h`, `YAMLProfileWriter.h`, Linux `perf` output formats, `sys::Process`, `BinaryContext`, `BoltAddressTranslation`, and BOLT disassembly maps that still contain original instruction addresses.

## Integration Points
Used by perf2bolt and can also provide in-memory trusted profile data to BOLT. It feeds `DataReader`-compatible branch, basic sample, and memory maps and is a friend of `YAMLProfileWriter`.

## Risks
Aggregation is sensitive to build IDs, PID filtering, mmap timing, kernel/user LBR transitions, fork/exec events, and perf output syntax. The header notes it must run while functions are disassembled because later states drop address maps needed for validation.

## Test/Build Signals
Signals include successful perf.data magic detection, complete build-id/mmap parsing, branch/basic/mem diagnostics, nonzero trace/sample counts, generated fdata/perf text/YAML files, and correct behavior with or without BAT.
