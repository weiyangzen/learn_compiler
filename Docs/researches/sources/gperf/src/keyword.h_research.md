# Research: sources/gperf/src/keyword.h

## Purpose
`keyword.h` defines the core keyword data model used throughout gperf, from raw parsed input lines to the enriched representation used by duplicate detection, search, and output generation.

## Important APIs/Data Structures
`struct Keyword` stores the raw keyword bytes, their length, trailing per-line text, and the original input line number.
`struct KeywordExt : public Keyword` adds selected-character signatures (`_selchars`, `_selchars_length`), duplicate chaining via `_duplicate_link`, algorithm-specific fields for undetermined characters and hash values, and output-specific state such as `_final_index`.
The header also declares `Keyword_Factory<KT>` and the global `empty_string`.

## Control Flow
Most logic is deferred to `keyword.cc` and `keyword.icc`, but the interface exposes the intended lifecycle: construct from parsed input, initialize selected-character state according to a `Positions` set, potentially chain duplicates, use the algorithm fields during search, and later free selected-character storage explicitly.

## Dependencies
It includes `<stddef.h>` and forward-declares `Positions`. When optimization is enabled it pulls in `keyword.icc` for inline method bodies.

## Integration Points
`input.cc` creates keyword instances through `Keyword_Factory`.
`hash-table.cc` relies on `_selchars`, `_selchars_length`, and `_allchars_length`.
`main.cc` manually walks `KeywordExt` objects, including duplicate chains, to release `_selchars`, `_rest`, `_allchars`, and the objects themselves after output generation.

## Risks
This representation mixes parsing state, search-state, duplicate-detection state, and output-state in one mutable struct hierarchy, which makes lifecycle assumptions dense.
Many fields are raw pointers with external ownership rules, especially `_allchars`, `_rest`, `_selchars`, and `_duplicate_link`.
The factory abstraction is virtual but used for a single explicit instantiation in this source set, so interface changes would ripple into parser and driver code quickly.

## Test/Build Signals
The most useful signal is end-to-end correctness: parsed keywords must survive through search and output, then be reclaimed without ownership errors.
Successful compilation of the explicit `KeywordExt` factory path is the direct build-time signal.
