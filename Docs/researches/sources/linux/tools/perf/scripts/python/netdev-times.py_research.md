# Research: sources/linux/tools/perf/scripts/python/netdev-times.py

## Purpose
This perf script reconstructs packet receive and transmit timelines from networking tracepoints, showing interrupt, softirq, NAPI, skb receive, transmit queue, xmit, and free timing.

## Important APIs and Data Structures
Global lists and dictionaries buffer raw event tuples, IRQ stacks by CPU, NET_RX softirq state, receive hunks, receive skb matches, and transmit queue/xmit/free state. `diff_msec`, `print_receive`, and `print_transmit` format output. Tracepoint callbacks append normalized tuples; `handle_*` functions correlate them by CPU or skb address.

## Control Flow
`trace_begin` parses ad hoc arguments (`tx`, `rx`, `dev=`, `debug`). Tracepoint callbacks only record events into `all_event_list`. `trace_end` sorts all events by timestamp, dispatches to handlers, then prints receive and/or transmit summaries plus optional buffer diagnostics.

## Dependencies
The script depends on perf's Python trace utility modules, `nsecs`, `nsecs_secs`, `nsecs_nsecs`, and `symbol_str` from those utilities. It expects kernel networking tracepoints with callback signatures matching this file.

## Integration Points
It integrates with `irq`, `napi`, `net`, and `skb` tracepoints under perf script. Filtering by device name is done at print time for receives and transmits.

## Risks
The event sort comparator uses an old cmp-style lambda that returns booleans rather than full ordering values, which can be fragile. Correlation relies on bounded FIFO-like lists keyed by skb address; address reuse, dropped events, or buffer overflow can lose matches. Some dead duplicate `return` code exists in `irq__softirq_exit`.

## Test and Build Signals
No unit test exists. A runtime signal is coherent timelines from `perf script -s netdev-times.py rx`, `tx`, or `dev=<name>` with optional debug buffer counts.
