# Research: sources/linux/tools/perf/builtin-mem.c

## Purpose

`builtin-mem.c` implements `perf mem`, a memory access profiling frontend. It records load/store memory events through PMU-specific memory event helpers and reports them either through normal `perf report --mem-mode` or as raw ASCII samples.

## Important APIs and Data Structures

- `cmd_mem()` is the builtin entry point and dispatches `record` and `report`.
- `struct perf_mem` stores command state: perf tool callbacks, input name, sort key, raw/report flags, physical address flag, data page size flag, user/kernel collection filters, selected operation bits, CPU list, and CPU bitmap.
- `parse_record_events()` handles `perf mem record -e`, including `-e list` and PMU-specific memory event parsing.
- `parse_mem_ops()` parses `--type load,store` into `MEM_OPERATION_LOAD` and `MEM_OPERATION_STORE`.
- `get_sort_order()` constructs default `perf report` sort strings based on operation and extra columns.

## Control Flow

`cmd_mem()` parses common options and subcommands. For `record`, `__cmd_record()` initializes memory events, parses record-specific options while preserving unknown workload arguments, builds a `perf record` argument vector, selects load/store/load-store memory event encodings, adds data sampling options (`-d`, `-W`, physical address, data page size, CPU list, user/kernel filters), and calls `cmd_record()`.

For `report`, `__cmd_report()` parses report options. If raw dumping is requested, `report_raw_events()` opens a perf session with memory-focused auxtrace synthesis, optional CPU filtering, symbol initialization, prints a header, and processes samples through `dump_raw_samples()`. Otherwise it constructs `perf report --mem-mode -n` plus an appropriate sort order and calls `cmd_report()`.

`dump_raw_samples()` resolves each sample, optionally hides unresolved symbols, marks the DSO as hit, and prints PID, TID, IP, data address, optional physical address, optional data page size, weight, data source, DSO, and symbol.

## Dependencies

The file depends on perf PMU memory-event support from `util/mem-events.h`, report sorting from `util/sort.h`, session/tool/data handling, auxtrace synthesis, symbol and map resolution, PMU enumeration, and sample formatting helpers. It also uses standard file/stat handling to infer stdin input in some cases.

## Integration Points

- Uses `perf_mem_events_find_pmu()`, `perf_pmu__mem_events_init()`, `perf_pmu__mem_events_parse()`, and `perf_mem_events__record_args()` to remain PMU-specific without hardcoding event encodings.
- Reuses `cmd_record()` and `cmd_report()` by constructing argument vectors rather than implementing full recording/report UI locally.
- Hooks raw reporting into `perf_session__process_events()` through `perf_tool.sample`.
- Shares global perf options such as `input_name`, `verbose`, and `symbol_conf.field_sep`.

## Risks

- PMU memory-event support is platform-dependent; record fails when no suitable PMU or memory events are available.
- Sort string construction uses fixed-size buffers and concatenation; new sort keys/options need size review.
- Raw output formatting has separate field-separator and aligned modes, so column changes must preserve both.
- `cmd_mem()` mixes `mem.input_name` defaults with global `input_name` used by report options, which requires care when changing input handling.
- Store-only reporting omits weight-based columns by design because stores lack cost information.

## Test/Build Signals

Useful checks include `perf mem record`, `perf mem record -e list`, custom `-e` selectors, `--type load`, `--type store`, `--type load,store`, CPU filtering, `--phys-data`, `--data-page-size`, `--all-user`, and `--all-kernel`. Reporting should be tested with default report mode, custom `--sort`, `--type-profile`, `--dump-raw-samples`, `--hide-unresolved`, custom field separators, and stdin perf.data input.
