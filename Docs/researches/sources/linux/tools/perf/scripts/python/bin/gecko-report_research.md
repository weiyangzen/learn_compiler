# Research: sources/linux/tools/perf/scripts/python/bin/gecko-report

## Purpose

`gecko-report` wraps `perf script` to convert perf data into Firefox Gecko profile JSON format.

## Important APIs/Data Structures

It invokes `perf script -s "$PERF_EXEC_PATH"/scripts/python/gecko.py`, with special handling for the exact argument string `-i -`.

## Control Flow

If arguments equal `-i -`, it runs `gecko.py` without forwarding arguments after `--`; otherwise it forwards all arguments after `--` to the Python script.

## Dependencies

It depends on `/bin/bash`, `perf`, `PERF_EXEC_PATH`, and `scripts/python/gecko.py`.

## Integration Points

It is a report wrapper for generating profile JSON consumable by Firefox profiling tools from perf script data.

## Risks

The `"$*"` comparison only detects exactly `-i -`. Quoting and argument forwarding differ between the stdin case and normal case.

## Test/Build Signals

Run against a perf.data file and confirm JSON profile output; also test `-i -` streaming input behavior.
