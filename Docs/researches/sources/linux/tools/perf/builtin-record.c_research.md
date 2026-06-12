# Research: sources/linux/tools/perf/builtin-record.c

## Purpose

`builtin-record.c` implements the `perf record` builtin. Its job is to configure event selectors, open kernel perf events, mmap their ring buffers, stream sample and sideband data into `perf.data` or a perf data directory, synthesize metadata needed by later readers, and finalize headers/build-id information for `perf report` and related tools.

The file covers more than simple sampling. It owns workload launch, target validation, event fallback/removal, AUX trace snapshot handling, output rotation, compression, optional asynchronous writes, BPF/off-CPU/text-poke setup, lost-sample accounting, and parallel streaming into per-mmap files.

## Important APIs/Data Structures

- `struct record` is the command state. It embeds `struct perf_tool`, `struct record_opts`, `struct perf_data`, session and evlist pointers, sideband evlist state, build-id policy, output rotation state, compression/accounting counters, thread masks, and per-thread streaming state.
- `struct switch_output` stores `--switch-output` state: whether rotation is enabled, whether it is signal/size/time triggered, timestamped filenames, max retained files, and the active rotation slot.
- `struct record_thread` represents a data streaming worker. It tracks the worker TID, CPU masks, control pipes, private pollfd array, mmap pointers assigned to the worker, sample and wake counts, and byte/compression counters.
- `struct thread_mask` pairs the CPU mask for mmap ownership with the CPU affinity mask for a streaming thread.
- `cmd_record()` is the public builtin entry. It parses CLI/config, creates the evlist, validates target and feature compatibility, configures auxtrace/off-CPU/tracking events, initializes thread masks, and then calls `__cmd_record()`.
- `__cmd_record()` is the main recording lifecycle. It creates the session, writes the initial header, opens and mmaps events, synthesizes metadata, starts workers/workload, drains mmap data until stop, writes tail metadata/lost samples, finalizes the output, and releases resources.
- `record__open()` opens each evsel with fallback logic, removes skippable failed events, applies filters, mmaps the evlist, and connects the evlist to the session.
- `record__mmap_read_all()`, `record__mmap_read_evlist()`, and `record__pushfn()` are the core data-drain path from perf mmap buffers to output files.
- `record__synthesize()` and `record__finish_output()` produce metadata records and final headers/build-id cache content.
- `record__aio_*()` functions implement optional POSIX AIO writes when built with AIO support.
- `zstd_compress()` and `record__comp_enabled()` implement `PERF_RECORD_COMPRESSED2` emission when compression is enabled.

## Control Flow

`cmd_record()` initializes locale and global perf state, creates an empty evlist, reads `perf_config()` through `perf_record_config()`, and parses `record_options`. If no workload or target is supplied, or `--uid` is supplied, it defaults to system-wide recording. It then enforces constraints such as cgroups requiring system-wide mode, latency not supporting system-wide mode, parallel streaming being incompatible with pipe/full AUX/affinity/AIO, and switch-output being incompatible with parallel streaming.

After option validation, `cmd_record()` initializes symbols and auxtrace, creates a default event list if no events were specified, validates the target, applies UID filters, creates CPU/thread maps, lets auxtrace adjust options, configures text-poke/off-CPU/tracking events, normalizes `record_opts`, initializes thread masks, caps AIO/compression levels, and calls `__cmd_record()`.

`__cmd_record()` installs signal handlers, initializes `rec->tool` callbacks, creates `perf_session`, initializes zstd state, creates the wakeup eventfd when available, records compression metadata in the environment, initializes header features, optionally prepares a child workload, configures evsel names and attrs, opens events via `record__open()`, writes the initial pipe/file header, sets up sideband events, and synthesizes initial metadata.

Once recording starts, the main thread starts parallel workers if configured, enables events when appropriate, starts the workload, processes initial delay/event-enable timers, marks triggers ready, writes `PERF_RECORD_FINISHED_INIT`, then enters a polling loop. Each loop drains normal and overwrite mmap buffers through `record__mmap_read_all()`, handles AUX snapshot triggers, rotates output on signal/size/time triggers, polls fds when no samples were drained, processes control-fd commands, handles event-enable timer expiry, and disables events during shutdown for non-empty targets.

Shutdown turns off triggers, synthesizes final BPF metadata, optionally snapshots AUX data on exit, reports workload exec failures, writes final init markers, stops worker threads, performs a synchronous final mmap drain, flushes AIO, waits for child exit, writes off-CPU data, synthesizes lost-sample records, synthesizes tail metadata, finalizes or rotates the output file, invokes perf hooks, prints the capture summary, tears down zstd/sideband/session state, and returns either perf errors or workload exit status.

## Dependencies

This file is heavily integrated with perf utility layers:

- Event parsing/configuration: `util/parse-events.h`, `util/evlist.h`, `util/evsel.h`, `util/record.h`, `util/target.h`, `util/parse-branch-options.h`, `util/parse-regs-options.h`, `util/clockid.h`.
- Data/session/header writing: `util/data.h`, `util/session.h`, `util/header.h`, `util/event.h`, `util/synthetic-events.h`, `util/tool.h`.
- Symbol/build-id handling: `util/symbol.h`, `util/build-id.h`, `dwarf-regs.h`, `perf.h`.
- Ring buffer and AUX trace support: `util/mmap.h`, `util/auxtrace.h`, `util/tsc.h`.
- Optional feature integrations: BPF event/filter/off-CPU helpers, libpfm event parsing, zstd compression, POSIX AIO, eventfd, pthread affinity, cgroup and namespace events.
- Topology and masks: `cputopo.h`, CPU/NUMA topology helpers, Linux bitmap helpers, `sched_setaffinity()`.
- Process/control plumbing: signals, `poll`, pipes, workload fork/exec helpers, control-fd parsing, event-enable timers, perf hooks.

## Integration Points

The main producer/consumer contract is with `builtin-report.c` and other perf data readers. `perf record` writes headers/features, event attrs/ids, time conversion, maps, comms, namespaces, cgroups, BPF metadata, build IDs, branch/AUX/compression metadata, lost samples, and `FINISHED_INIT`/`FINISHED_ROUND` markers so later tools can resolve samples.

The `perf_tool` callback table is central. During recording it routes synthesized events through `process_synthesized_event()`, real samples through `process_sample_event()` for build-id hit marking and timestamp boundaries, mmap events through wrappers that ignore kernel maps already created by the session, and timestamp-boundary updates through itrace/AUX callbacks.

The evlist is configured and opened here but used by many helpers. `evlist__config()`, `evsel__open()`, `evlist__mmap_ex()`, `evlist__enable/disable()`, `evlist__ctlfd_process()`, and sideband `evlist__start_sb_thread()` define the runtime interaction with kernel perf fds.

Parallel streaming changes the on-disk format by setting `data.is_dir`, enabling `HEADER_DIR_FORMAT`, creating data directory files, assigning each mmap to a per-file output, and aggregating per-thread counters at shutdown. Output rotation uses `perf_data__switch()` and repeats synthesis around each new file so each segment remains analyzable.

Auxtrace integration is both configuration-time and runtime. `record__auxtrace_init()` parses snapshot/sample/filter options; `record__process_auxtrace()` writes AUX records and indexes file offsets; snapshot triggers are driven by SIGUSR2/control commands/exit paths.

## Risks

- The file has many feature compatibility checks. Adding a new mode can easily conflict with parallel streaming, pipe mode, AIO, AUX trace, output rotation, timestamp filenames, or build-id collection if constraints are not mirrored in `cmd_record()`.
- Signal and polling interactions are delicate. `done`, `signr`, `child_finished`, `done_fd`, SIGUSR2 triggers, SIGALRM rotation, and workload exec failure signaling all interact with the main polling loop.
- Output accounting drives stop conditions and rotation. Bugs in `bytes_written`, `thread_bytes_written`, compression accounting, AIO position tracking, or per-file writes can corrupt size-limit behavior or file headers.
- AIO and compression paths have different ownership/lifetime rules than synchronous writes. `record__aio_pushfn()` increments mmap refcounts to protect pending buffers; missed `perf_mmap__put()` paths would leak or use freed memory.
- Event fallback/removal in `record__open()` can alter evlist indices and tracking-event ownership. Changes must preserve id/header consistency and ensure at least one non-dummy recording event survives.
- Parallel streaming depends on CPU masks, pollfd duplication, and per-thread mmap ownership. Overlapping or empty masks are rejected, but updates to topology parsing or pollfd mapping can misroute wakeups or lose data.
- Build-id behavior is mode-sensitive. Compression disables end-of-session build-id scanning, build-id-in-mmap disables header build-id collection, and switch-output disables build-id cache by default unless explicitly overridden.
- Tail synthesis and output switching are order-sensitive. `FINISHED_INIT`, synthesized maps/comms, workload synthesis, and final header rewrite must remain consistent for report-side ordered processing.

## Test/Build Signals

Useful build signals are successful compilation with the relevant optional feature combinations: baseline perf tools, `HAVE_AIO_SUPPORT`, `HAVE_ZSTD_SUPPORT`, `HAVE_LIBBPF_SUPPORT`, `HAVE_LIBPFM`, eventfd, and pthread affinity support. Conditional stubs exist for unsupported AIO and BPF skeleton builds, so both enabled and disabled builds matter.

Runtime smoke signals include `perf record true`, `perf record -a -- sleep 1`, `perf record -g -- <workload>` followed by `perf report`, and default-event recording when no `-e` is supplied. Debug messages `"perf record opening and mmapping events"`, `"perf record done opening and mmapping events"`, and `"perf record has started"` are explicitly used by tests.

Feature-focused checks should cover `--switch-output=signal/size/time`, `--switch-max-files`, `--timestamp-filename`, `--max-size`, `--aio`, `--compression-level`, `--threads=cpu/core/package/numa/user`, `--control` stop/snapshot commands, AUX snapshot mode, `--off-cpu`, `--latency`, `--buildid-mmap`, and lost-sample reporting. Negative tests should assert documented incompatibilities, such as parallel streaming with pipe mode, AIO, full AUX tracing, `--per-thread`, affinity, or switch-output.
