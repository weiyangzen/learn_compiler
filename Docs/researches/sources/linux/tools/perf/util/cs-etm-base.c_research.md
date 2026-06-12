# Research: sources/linux/tools/perf/util/cs-etm-base.c

## Purpose
Handles CoreSight ETM auxtrace metadata validation and optional metadata printing before delegating full processing to OpenCSD-backed code.

## Important APIs/data structures
Exports `cs_etm__process_auxtrace_info`. Internal format arrays map ETMv3, ETMv4, ETE, and global header fields to printable labels.

## Control flow
The entry point validates the auxtrace info event size, reads the header version from private data, rejects versions newer than supported, optionally prints global and per-CPU metadata when `dump_trace` is enabled, then calls `cs_etm__process_auxtrace_info_full`.

## Dependencies
Depends on `cs-etm.h`, perf auxtrace event layout, errno/inttypes, stdout printing, and global `dump_trace`.

## Integration points
Used as the front door for CS-ETM auxtrace info records, allowing minimal diagnostics even when deeper decoder support is separated.

## Risks
Metadata parsing relies on version-specific offsets and magic values. Unknown newer parameters are printed only for v1/v2-style records. Bad magic or header versions abort processing.

## Test/build signals
Test auxtrace headers for versions 0, 1, 2, unknown future versions, ETMv3/ETMv4/ETE magic values, short event sizes, and dump-trace formatting.
