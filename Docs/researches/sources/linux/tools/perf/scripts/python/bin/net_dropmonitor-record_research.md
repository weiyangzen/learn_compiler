# Research: sources/linux/tools/perf/scripts/python/bin/net_dropmonitor-record

## Purpose

`net_dropmonitor-record` records kernel socket-buffer drop events for later analysis.

## Important APIs/Data Structures

It is a Bash wrapper invoking `perf record -e skb:kfree_skb $@`.

## Control Flow

The script forwards all arguments to `perf record` while forcing the `skb:kfree_skb` tracepoint event.

## Dependencies

It depends on `/bin/bash`, `perf`, and the `skb:kfree_skb` tracepoint.

## Integration Points

It pairs with `net_dropmonitor-report`, which runs the Python net drop monitor script over the recorded data.

## Risks

The unquoted `$@` can split arguments unexpectedly. Tracepoint availability and permissions are required.

## Test/Build Signals

Run while generating network drops and verify `perf.data` contains `skb:kfree_skb` samples.
