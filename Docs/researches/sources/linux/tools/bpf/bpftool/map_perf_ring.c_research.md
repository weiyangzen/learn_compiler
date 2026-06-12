# Research: sources/linux/tools/bpf/bpftool/map_perf_ring.c

## Purpose
`map_perf_ring.c` implements `bpftool map event_pipe`, which reads events from a `BPF_MAP_TYPE_PERF_EVENT_ARRAY` map and prints BPF output samples or lost-event notifications in plain text or JSON.

## Important APIs/Data Structures
- `MMAP_PAGE_CNT` fixes perf-buffer mmap pages at 16.
- `struct perf_event_sample` describes sample records with timestamp, size, and raw data.
- `struct perf_event_lost` describes lost-record events.
- `struct event_pipe_ctx` tracks all-CPU mode or a specific `(cpu, index)` map key.
- `print_bpf_output()` is the raw perf-buffer callback.
- `do_event_pipe()` parses arguments, creates the perf buffer, handles signals, and polls until stopped.

## Control Flow
`do_event_pipe()` resolves a map fd and info with `map_parse_fd_and_info()`, verifies the map type is `BPF_MAP_TYPE_PERF_EVENT_ARRAY`, parses optional `cpu N index M` arguments, and configures `perf_buffer_raw_opts`. It creates a raw perf buffer using `perf_buffer__new_raw()` with a software `PERF_COUNT_SW_BPF_OUTPUT` event attr, installs signal handlers that set `stop`, starts a JSON array if needed, then polls every 200 ms until interrupted. The callback formats `PERF_RECORD_SAMPLE` data or `PERF_RECORD_LOST` counts.

## Dependencies
The file depends on libbpf perf-buffer APIs, Linux perf event structures/constants, BPF map parsing from `map.c`/`common.c`, JSON writer APIs, and `fprint_hex()`/`print_data_json()` from shared code. Runtime behavior depends on perf-event support and a correctly populated perf-event-array map.

## Integration Points
`map.c` registers `event_pipe` in its command table and routes to `do_event_pipe()`. `main.c` owns JSON writer setup. `common.c` provides raw data JSON helpers and hex formatting. BPF programs that call `bpf_perf_event_output()` produce the records consumed here.

## Risks
The signal handler calls `fprintf()`, which is not async-signal-safe. The callback uses `container_of()` based on event type and assumes record layout matches the perf buffer's raw format. In filtered mode, both `cpu` and `index` must be specified, and the chosen map key must correspond to the perf event array setup. JSON output is a streaming array that closes only on graceful loop exit.

## Test/Build Signals
Runtime validation requires a perf-event-array map fed by a BPF program. Check all-CPU polling, filtered `cpu N index M`, SIGINT/SIGTERM exit, plain sample hex output, JSON sample data arrays, and lost-event reporting. Failure signals include non-perf-event-array maps, invalid CPU/index strings, perf buffer creation errors, and poll errors other than `-EINTR`.
