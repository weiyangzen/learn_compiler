# Research: sources/linux/tools/perf/tests/shell/diff.sh

## Purpose
Smoke-tests `perf diff` across two and three perf.data files.

## Important APIs/Data Structures
Uses `perf_has_symbol.sh`, target symbol `test_loop`, workload `perf test -w thloop`, `perf record`, `perf report -q`, and `perf diff`.

## Control Flow
After symbol availability check, `make_data` records a file and confirms the symbol appears in report output. The two-file and three-file tests create datasets and require `perf diff` output to include `test_loop`.

## Dependencies
Requires test workload symbols, perf record/report/diff, and record permissions.

## Integration Points
Validates diff command consumption of normal perf.data outputs.

## Risks
The script reuses `err` for command substitution results and global failure state, so shell semantics are a little fragile.

## Test/Build Signals
Exit 2 via missing symbol helper, exit 1 for record/report/diff failures, exit 0 for success.
