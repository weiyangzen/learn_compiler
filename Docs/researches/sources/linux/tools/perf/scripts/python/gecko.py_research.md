# Research: sources/linux/tools/perf/scripts/python/gecko.py

## Purpose

`gecko.py` converts perf samples into Firefox's Gecko Profile JSON format so captured CPU profiles can be loaded in `profiler.firefox.com`. It can save the JSON file directly or start a local HTTP server and open the Firefox Profiler import URL automatically.

## Important APIs and Data Structures

The script defines type aliases for string, stack, frame, category, and millisecond IDs. Gecko profile rows are modeled with `NamedTuple` classes:

- `Frame` stores string ID, JS relevance, window ID, implementation metadata, source location placeholders, category, and subcategory.
- `Stack` stores an optional prefix stack ID plus frame ID.
- `Sample` stores stack ID, timestamp in milliseconds, and responsiveness.

`Thread` is a dataclass builder for one profiled thread. It interns strings, frames, and stacks through `_intern_string()`, `_intern_frame()`, and `_intern_stack()`, appends samples with `_add_sample()`, and emits Gecko thread JSON through `_to_json_dict()`.

Global state includes `start_time`, `CATEGORIES`, `PRODUCT`, `output_file`, `tid_to_thread`, and `http_server_thread`. `process_event(param_dict)`, `trace_begin()`, and `trace_end()` are perf lifecycle hooks.

## Control Flow

`main()` parses category colors and optional `--save-only`, initializes the global Gecko category list, and exits setup. Perf then invokes `trace_begin()`, which starts a local HTTP server thread when no save-only path was requested.

For each perf event, `process_event()` converts `sample.time` from nanoseconds to milliseconds, records the first timestamp as `start_time`, extracts PID, TID, and command name, and builds a root-to-leaf stack. If callchain data exists, frames are formatted as `symbol (in dso)` and reversed; otherwise the event's top-level `symbol` and `dso` are used. The relevant `Thread` builder is created or reused by TID and receives the sample.

At trace end, the script serializes all thread builders into a Gecko profile object with `meta`, `libs`, `threads`, `processes`, and `pausedRanges`. With `--save-only`, it writes the chosen file. Without it, it writes `gecko_profile.json`, opens `https://profiler.firefox.com/from-url/<local-url>`, and serves the file from the current directory with CORS enabled for the profiler origin.

## Dependencies

The script depends on perf's Python trace context and Core modules from the path rooted at `PERF_EXEC_PATH`. It uses standard libraries including `json`, `argparse`, `threading`, `webbrowser`, `urllib.parse`, `dataclasses`, `http.server`, and typing helpers. `PRODUCT` is derived by running `uname -op` through `os.popen`.

The automatic viewer path depends on a browser, network access to `profiler.firefox.com`, and an available local HTTP server port using the default behavior of `http.server.test`.

## Integration Points

Perf integrates through the global `process_event`, `trace_begin`, and `trace_end` functions. Event dictionaries are expected to contain `sample.time`, `sample.pid`, `sample.tid`, `comm`, and either `callchain` entries with `sym.name` and `dso`, or top-level `symbol` and `dso`.

The generated JSON integrates with Firefox Profiler's Gecko profile schema. The local server integration uses `CORSRequestHandler` to permit `https://profiler.firefox.com` to fetch `gecko_profile.json`.

## Risks

`trace_begin()` starts `http.server.test` with default command-line behavior, which can bind the default port and may conflict with another local service. The script imports `system`, `random`, and some typing helpers that are not used, which is minor but signals loose cleanup.

`_intern_stack()` annotates `stackMap` as a tuple-key dictionary but uses string keys, so type hints do not match implementation. Kernel/user classification is based on frame strings containing `kallsyms`, `/vmlinux`, or ending with `.ko)`, which can misclassify unusual DSOs. If no samples arrive, `start_time` remains `None`; profiler consumers must tolerate that.

The script writes output files with normal `open()` and no exception handling around write or browser launch. Thread identity is keyed only by TID, so profiles from systems where TIDs can be reused during a capture may merge data.

## Test and Build Signals

Unit-level validation can feed synthetic perf event dictionaries and inspect that `Thread._to_json_dict()` produces expected string, frame, stack, and sample tables. CLI smoke tests should cover default output and `--save-only <file>`, plus custom category colors.

End-to-end validation is `perf record -a -g -F 99 ...` followed by `perf script report gecko` or combined `perf script gecko ...`. Success signals are a valid JSON file, nonempty `threads`, importability by Firefox Profiler, and successful local serving when not using `--save-only`.
