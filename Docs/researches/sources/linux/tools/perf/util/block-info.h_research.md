# Research: sources/linux/tools/perf/util/block-info.h

## Purpose
Declares data structures and APIs for perf's block-level cycle report.

## Important APIs/Data Structures
`struct block_info` stores one reported program block and its cycle/counter metrics. `struct block_fmt` maps a block report column to perf's `perf_hpp_fmt`. The enum `PERF_HPP_REPORT__BLOCK_*` names supported block columns. `struct block_report` owns a block histogram plus its registered formats.

## Control Flow
The header has no runtime control flow. It defines the report construction, comparison, deletion, browsing, and percentage APIs used by block-report code.

## Dependencies
It includes Linux types, hist support, symbols, sort infrastructure, and UI declarations because its structs embed or reference those types.

## Integration Points
Perf report and annotation code use these declarations to create per-evsel block reports, sort block hist entries, browse output, and free allocated block metadata.

## Risks
`struct block_info` owns the dynamically allocated `br_cntr` pointer, so users must delete it through `block_info__delete()`. Column enum ordering must stay aligned with the implementation's column metadata array.

## Test/Build Signals
Build signal is consistency between the enum values and `block_columns` initialization in the implementation. Runtime signals include valid hpp columns for every requested enum and no leaks when freeing block reports.
