# Research: sources/linux/tools/perf/scripts/python/flamegraph.py

## Purpose

`flamegraph.py` converts perf script events into a D3 flame graph representation. It can emit either a standalone HTML report or raw JSON stacks. It supports a focused event filter and can be used in both recorded-report mode and combined live `perf script flamegraph` mode.

## Important APIs and Data Structures

`Node` is the core tree structure. Each node has a frame name, a library type (`root`, `kernel`, or user-space empty string), a sample count value, and child nodes. `Node.to_json()` emits compact keys `n`, `l`, `v`, and `c` for d3-flame-graph.

`FlameGraphCLI` owns parsed arguments and a root `Node("all", "root")`. Important methods are:

- `get_libtype_from_dso()` classifies kernel frames from `[kernel.kallsyms]` or `/vmlinux`.
- `find_or_create_node()` interns child nodes by name under a parent.
- `process_event(event)` consumes perf event dictionaries, filters by event name, groups by command/PID, adds reversed callchain frames or a single symbol, and increments the leaf value.
- `get_report_header()` shells out to `perf report --header-only` for context metadata when an input perf.data file exists.
- `trace_end()` serializes stacks and writes HTML or JSON output.

At module entry, argparse sets output format, output path, template path, color scheme, hidden input path, download permission, and event name. The module then publishes `process_event` and `trace_end` globals for perf.

## Control Flow

In a normal run, argparse constructs `cli`, and perf invokes `cli.process_event` for every event dictionary. The tree starts with command-level nodes, using kernel classification for PID 0 and user classification for nonzero PIDs. Callchains are reversed so root frames precede leaves; samples without callchains use the event's symbol and DSO.

At trace end, the stack tree is JSON-encoded. For HTML output, the script tries to read a local d3-flame-graph template. If the template is missing, it can prompt or use `--allow-download` to fetch the jsDelivr template and verify a hard-coded MD5. If template reading fails, it falls back to `MINIMAL_HTML`. It substitutes JSON and options into the template and writes to the requested output or stdout.

## Dependencies

Standard dependencies are `argparse`, `hashlib`, `io`, `json`, `os`, `subprocess`, `sys`, typing helpers, and `urllib.request`. HTML output depends on d3 and d3-flame-graph assets, either through a local template, downloaded jsDelivr template, or the minimal fallback that references CDN scripts and CSS.

Recorded-report context depends on the `perf` executable being in `PATH` so `perf report --header-only` can run.

## Integration Points

The script integrates with perf through `process_event` and `trace_end` global functions. It expects perf event dictionaries with keys such as `comm`, `sample.pid`, optional `sample.tid`, optional `ev_name`, optional `callchain`, `symbol`, and `dso`.

It also integrates with the `perf script report flamegraph` and `perf script flamegraph` command forms. The hidden `--input` argument supports perf-provided input file selection; `--input -` signals live mode where no report header can be read and template downloads are disabled unless already allowed by mode.

## Risks

`find_or_create_node()` keys children only by frame name, not by library type, so identical symbol names from different DSOs can merge. Event dictionaries missing expected keys such as `comm` or `sample` can raise exceptions. HTML generation may require network access or a local template; in live mode missing templates cause a hard exit rather than prompting for download.

The downloaded template MD5 is pinned. Any upstream template update triggers an interactive prompt, which can block automated usage. The minimal fallback still references external CDN assets, so fully offline HTML rendering may be incomplete.

## Test and Build Signals

Unit-level checks can instantiate `FlameGraphCLI`, feed synthetic event dictionaries with and without callchains, and verify the JSON tree shape. CLI smoke tests should cover `--format json -o -`, `--format html` with a local template, missing-template fallback, and `--event` filtering.

End-to-end validation is `perf record -a -g -F 99 ...` followed by `perf script report flamegraph`, confirming a nonempty `flamegraph.html` or `stacks.json`. Header inclusion also requires `perf report --header-only` to succeed.
