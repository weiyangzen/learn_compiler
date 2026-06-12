# Research: sources/linux/tools/perf/util/data-convert.h

## Purpose
`data-convert.h` declares the small option and entry-point interface shared by perf data conversion backends. It lets command code call CTF and JSON converters with a common option set.

## Important APIs/Data Structures
- `struct perf_data_convert_opts` carries conversion flags: `force`, `all`, `tod`, and optional `time_str`.
- `bt_convert__perf2ctf()` is declared only when Babeltrace support is enabled.
- `bt_convert__perf2json()` is always declared for the JSON backend.

## Control Flow
The header has no runtime flow. Command code fills `perf_data_convert_opts` and dispatches to the selected backend. Each backend interprets unsupported options locally, for example JSON rejects `all` and `tod`.

## Dependencies
- Depends only on `<stdbool.h>` for the option flags.
- CTF declaration is gated by `HAVE_LIBBABELTRACE_SUPPORT`.

## Integration Points
- Included by `data-convert-bt.c`, `data-convert-json.c`, and perf data-convert command code.
- Provides a stable signature for input perf.data path, output path, and conversion options.

## Risks
- Shared option fields do not imply uniform support across backends; callers must surface backend errors clearly.
- The `bt_` prefix is historical and applies to JSON as well, which can be confusing for new call sites.

## Test/Build Signals
- Compile conversion code with and without Babeltrace support.
- Command-level tests should verify `--force`, `--all`, `--tod`, and `--time` handling for each backend.
