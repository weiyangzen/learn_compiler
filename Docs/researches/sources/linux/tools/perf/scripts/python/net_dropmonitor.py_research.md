# Research: sources/linux/tools/perf/scripts/python/net_dropmonitor.py

## Purpose
This script summarizes packet drop locations by counting `skb:kfree_skb` tracepoints and resolving kernel instruction addresses through `/proc/kallsyms`.

## Important APIs and Data Structures
`drop_log` maps stringified drop locations to counts. `kallsyms` is a sorted list of `(address, name)` pairs. `get_kallsyms_table` reads symbols, `get_sym` performs a binary search for nearest symbol, and `print_drop_table` prints location, offset, and count.

## Control Flow
`trace_begin` announces tracing. The `skb__kfree_skb` callback increments the location counter for each packet free event. `trace_end` reads kallsyms and prints the accumulated table.

## Dependencies
It depends on perf Python trace utilities from `PERF_EXEC_PATH`, `Core`, `Util`, and kernel `/proc/kallsyms` access. Tracepoint argument names must match the expected `skb__kfree_skb` callback signature.

## Integration Points
The file integrates with perf script's generated Python tracepoint callback mechanism. It is meant for sessions capturing `skb:kfree_skb`.

## Risks
If `/proc/kallsyms` is hidden or address-restricted, symbol names may be unavailable or low fidelity. The script counts frees at a location but does not inspect drop reasons beyond receiving the `reason` argument. Drop locations are stored as strings and converted back to integers during symbol lookup.

## Test and Build Signals
No standalone test exists. Expected runtime signal is a table after Ctrl-C or script end with nonzero counts for observed drop sites.
