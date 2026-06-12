# Research: sources/linux/tools/perf/scripts/python/bin/net_dropmonitor-report

## Purpose

`net_dropmonitor-report` runs the Python net drop monitor report over perf data.

## Important APIs/Data Structures

It invokes `perf script -s "$PERF_EXEC_PATH"/scripts/python/net_dropmonitor.py $@`.

## Control Flow

All arguments are forwarded to `perf script`, which loads the net drop monitor Python script.

## Dependencies

It depends on `/bin/bash`, `perf`, `PERF_EXEC_PATH`, and `scripts/python/net_dropmonitor.py`.

## Integration Points

It consumes data produced by `net_dropmonitor-record` or another recording containing `skb:kfree_skb`.

## Risks

Arguments are unquoted, which can alter values containing spaces. Missing script path or missing tracepoint samples yields no useful report.

## Test/Build Signals

Run on compatible perf data and expect a table of dropped frames from `net_dropmonitor.py`.
