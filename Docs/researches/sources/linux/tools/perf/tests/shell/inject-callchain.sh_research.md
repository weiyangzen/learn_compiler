# Research: sources/linux/tools/perf/tests/shell/inject-callchain.sh

## Purpose
Tests converting DWARF callchains to regular callchains with `perf inject --convert-callchain`.

## Important APIs/Data Structures
Uses DWARF feature check, `perf record --call-graph dwarf`, `perf inject`, `perf report --no-children`, and `diff`.

## Control Flow
The script records `noploop` with DWARF callchains, converts the data, generates reports for original and converted files, and diffs them while ignoring differences that are only removed inlined-function lines.

## Dependencies
Requires DWARF support, perf inject, and callchain-capable recording.

## Integration Points
Validates compatibility between record, inject conversion, and report rendering.

## Risks
Report nondeterminism can appear as diffs. The filter only ignores lines removed with `(inlined)`.

## Test/Build Signals
Exit 2 if DWARF unavailable; exit 1 if unexpected report differences remain.
