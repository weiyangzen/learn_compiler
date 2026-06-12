# Research: sources/linux/tools/perf/builtin-inject.c

## Purpose

`builtin-inject.c` implements `perf inject`, a perf.data stream/file transformer. It can repipe events unchanged, inject or rewrite build IDs, synthesize instruction-trace events, merge JIT dump data, strip non-synthesized events, correlate VM time, merge guest perf.data events into host data, merge scheduler statistics, and convert DWARF stack/register samples into normal callchains.

## Important APIs and Data Structures

- `struct perf_inject` owns the active `perf_tool`, input session, output `perf_data`, build-id rewrite mode, AUX/itrace state, JIT and scheduler options, feature-section copies, guest session state, cached event buffers, and callchain conversion storage.
- `enum build_id_rewrite_style` selects no rewrite, lazy/all header build-id injection, or lazy/all mmap2 build-id rewriting.
- `struct guest_session`, `struct guest_id`, `struct guest_tid`, and `struct guest_vcpu` support guest perf.data ingestion, ID remapping, VCPU-to-host-CPU tracking, timestamp conversion, and temporary guest event staging.
- Repipe helpers such as `perf_event__repipe_synth()`, `perf_event__repipe_sample()`, `perf_event__repipe_mmap()`, `perf_event__repipe_mmap2()`, and `perf_event__repipe_auxtrace()` write transformed records to output.
- Build-id helpers include `findnew_dso()`, `dso__read_build_id()`, `tool__inject_build_id()`, `tool__inject_mmap2_build_id()`, and `perf_event__inject_buildid()`.
- Command entry points are `cmd_inject()` and `__cmd_inject()`.

## Control Flow

`cmd_inject()` parses options, validates incompatible modes such as `--strip` without `--itrace`, opens output unless updating in place, chooses a build-id rewrite style, initializes a broad repiping `perf_tool`, creates the input session, saves original feature-section offsets, writes pipe headers when needed, validates known build IDs and callchain-conversion requirements, initializes symbols, and calls `__cmd_inject()`.

`__cmd_inject()` specializes the tool callbacks according to the selected mode. Build-id and sched-stat modes process mmap/fork/tracing records so DSO and task state is available. Itrace mode routes AUXTRACE records through decoder support and may reserve extra header space. Guest-data mode starts a separate guest session into a temporary file, waits for host initialization, maps guest IDs to unused host IDs, synthesizes new attrs/id indexes/build IDs, and interleaves guest events based on converted timestamps. Convert-callchain mode resolves DWARF callchains and rewrites samples without user stack/register payloads.

After `perf_session__process_events()`, guest mode flushes remaining guest events. For file output, the code updates header feature bits, copies selected original feature sections, writes a new injected header, and optionally copies host or guest kcore directories.

## Dependencies

This file depends on most of perf's data-processing stack: sessions, evlists, evsels, machines, maps, DSOs, namespaces, build IDs, synthetic events, AUXTRACE/itrace, JIT support, callchain resolution, TSC conversion, zstd decompression, feature-section copying, and parse-options. Conditional paths depend on `HAVE_JITDUMP`, `HAVE_LIBTRACEEVENT`, and `HAVE_LIBDW_SUPPORT`.

## Integration Points

`perf inject` is a bridge between perf.data readers and writers. It uses `__perf_session__new()` callbacks to parse input, `perf_data__write()` for output, `perf_header__write_pipe()` and `perf_session__inject_header()` for output metadata, synthetic-event helpers to generate attrs, build IDs, mmap2 records, id indexes, and samples, and auxtrace decoders through `session->itrace_synth_opts`. Guest merging integrates host context-switch events with guest event IDs and timestamp conversion to make guest samples appear in the host timeline.

## Risks

The command has many mutually interacting modes, and callback replacement in `__cmd_inject()` determines correctness. Build-id lazy modes require ordered timestamps so mmap records precede samples. Guest merging assumes QEMU/libvirt thread names of the form `CPU N/KVM`, valid guest sample IDs, valid TSC conversion data, and context switches with CPU data. Feature-section copying must preserve only sections still valid after rewriting. In-place update is guarded by `--force` but changes the input file path directly. `copy_kcore_dir()` and guest kcore copying invoke shell commands built from paths, so path handling deserves care.

## Test and Build Signals

Build signals include successful compilation across JIT, libtraceevent, libdw, and auxtrace configurations. Functional signals include identity repiping from file to file and pipe to pipe, `--build-ids`, `--buildid-all`, `--mmap2-buildids`, `--known-build-ids`, `--itrace`, `--strip --itrace`, `--sched-stat`, `--jit` when enabled, `--guest-data`, `--vm-time-correlation`, and `--convert-callchain`. Regression checks should verify output headers, feature bits, event ordering, id-index consistency, build-id presence, kcore directory copying, rejected pipe use for callchain conversion, and cleanup of temporary guest files.
