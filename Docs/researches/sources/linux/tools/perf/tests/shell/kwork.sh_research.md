# Research: sources/linux/tools/perf/tests/shell/kwork.sh

## Purpose
Tests `perf kwork` record, report, latency, timehist, and top modes.

## Important APIs/Data Structures
Uses root permission check, temporary perf data, `perf kwork record`, `report`, `latency`, `timehist`, and `top`.

## Control Flow
As root, the script records kernel work events while sleeping for one second, then checks each reporting mode for expected table headers.

## Dependencies
Requires root and kernel tracing events needed by perf kwork.

## Integration Points
End-to-end smoke test for the kwork command family.

## Risks
Output header strings are formatting-sensitive. Root-only behavior means many environments skip.

## Test/Build Signals
Non-root exits 2. Missing expected headers set `err=1`.
