# Research: sources/linux/tools/perf/util/powerpc-vpadtl.c

## Purpose
`powerpc-vpadtl.c` decodes PowerPC VPA Dispatch Trace Log auxtrace data and synthesizes perf samples that can be interleaved with ordered perf events.

## Important APIs/Data Structures
- `struct powerpc_vpadtl` owns auxtrace callbacks, queues, heap, session, machine, PMU type, and synthetic sample ID.
- `struct powerpc_vpadtl_queue` tracks one auxtrace queue's buffer, timestamp, boot timebase, frequency, CPU, and decode position.
- `powerpc_vpadtl_process_auxtrace_info()` is the exported entry point for `PERF_RECORD_AUXTRACE_INFO`.
- `struct powerpc_vpadtl_entry` is the record layout consumed from the aux buffer, declared elsewhere.

## Control Flow
Auxtrace-info processing allocates decoder state, installs auxtrace callbacks on the session, synthesizes an output event if VPA DTL data was selected, and processes auxtrace indexes. Queue setup reads the initial boot timebase/frequency record, computes the first timestamp, and inserts queues into a min-heap. As normal ordered events arrive, queues with earlier timestamps are decoded and converted into synthetic `PERF_RECORD_SAMPLE` events. In dump mode, auxtrace records are printed directly instead of synthesized.

## Dependencies
- Perf auxtrace queues, heap, buffers, session delivery, evlist/evsel, data file access, samples, and tool callbacks.
- PowerPC endian conversion and `struct powerpc_vpadtl_entry`.
- Global `dump_trace` behavior from perf debug/reporting paths.

## Integration Points
- Hooks into perf session auxtrace handling through the `struct auxtrace` callback table.
- Produces synthetic samples named `vpa-dtl` so perf report/script can display DTL entries alongside other events.
- Uses `PERF_SYNTH_POWERPC_VPA_DTL` and auxtrace info private fields defined for this decoder.

## Risks
- Timestamp conversion uses double arithmetic from timebase and frequency, which may lose precision for large values.
- Buffer parsing assumes records are aligned to `sizeof(struct powerpc_vpadtl_entry)` and silently truncates partial records.
- `sample.raw_size = sizeof(record)` appears to use pointer size rather than record size, which is a potential display/data bug.
- Requires ordered events; unordered sessions return `-EINVAL`.

## Test/Build Signals
- Build is PowerPC/perf auxtrace dependent and requires the VPA DTL record definitions.
- Runtime signals include successful `perf report`/`perf script` output for VPA DTL auxtrace data and `-D` dump output.
- Tests should cover boot timebase records, partial buffers, multi-queue timestamp ordering, and missing selected VPA events.
