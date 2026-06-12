# Research: sources/linux/tools/perf/tests/shell/lib/perf_has_symbol.sh

## Purpose
Provides shell helpers to detect whether perf test binaries expose a required symbol.

## Important APIs/Data Structures
Defines `perf_has_symbol` and `skip_test_missing_symbol`; uses `perf test -vv -F "Symbols"` and grep.

## Control Flow
`perf_has_symbol` returns success if the named symbol appears at line end in symbol test output. `skip_test_missing_symbol` exits 2 when not found.

## Dependencies
Requires perf's Symbols test and grep.

## Integration Points
Used by annotate and diff shell tests to skip when built without needed symbols.

## Risks
Line-end symbol matching assumes current `perf test -vv -F Symbols` formatting.

## Test/Build Signals
Return 0 for found symbol; helper exits 2 for missing symbol.
