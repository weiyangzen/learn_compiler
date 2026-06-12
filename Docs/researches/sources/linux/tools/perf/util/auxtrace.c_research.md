# Research: sources/linux/tools/perf/util/auxtrace.c

## Purpose
Implements perf's generic AUX area tracing framework. It manages AUX mmaps during recording, queues AUX data for decoding, indexes AUX records in perf.data, parses instruction-trace and AUX sampling options, dispatches auxtrace metadata to architecture decoders, and resolves address filters.

## Important APIs/Data Structures
Key APIs include `auxtrace_mmap__mmap()`, `auxtrace_mmap__read()`, `auxtrace_queues__add_event()`, `auxtrace_queues__add_sample()`, `auxtrace_heap__add()`, `perf_event__process_auxtrace_info()`, `perf_event__process_auxtrace()`, `itrace_do_parse_synth_opts()`, and `auxtrace_parse_filters()`. Internal structures include queue arrays, heap items, index chunks, cache entries, and address-filter parser state defined with the header.

## Control Flow
Recording setup initializes mmap parameters, maps AUX buffers, reads head/tail positions, creates `PERF_RECORD_AUXTRACE` events, and advances aux tails after consumers process data. Decoding setup receives `PERF_RECORD_AUXTRACE_INFO`, switches on auxtrace type, and calls the matching decoder initializer. AUX records are either processed immediately by the active decoder or queued through index/sample scanning. `itrace_do_parse_synth_opts()` parses compact `--itrace` option strings into synthesis flags. Address-filter control flow parses textual filters, resolves kernel or DSO symbols, converts them to resolved numeric filters, and attaches them to evsels.

## Dependencies
The file depends on perf evlist/evsel/session/record APIs, mmap and perf_event ABI structures, architecture decoder entry points (`intel-pt`, `intel-bts`, `cs-etm`, `arm-spe`, `hisi-ptt`, `s390-cpumsf`, `powerpc-vpadtl`), kallsyms parsing, DSO/symbol loading, and perf API feature probes.

## Integration Points
It is the central dispatcher used by perf record/report/script/inject paths for AUX data. Decoder implementations register via `struct auxtrace` callbacks stored in `session->auxtrace`; recording implementations register through `struct auxtrace_record`. It also integrates with evsel grouping for AUX sampling and `aux-action`.

## Risks
The code handles file offsets, pipe copies, one-mmap data, 32-bit buffer splitting, and compat 64-bit head/tail access, so off-by-one or overflow mistakes can corrupt trace data. Option parsing is compact and easy to regress. Address-filter symbol resolution depends on `/proc/kallsyms`, DSO symbol availability, and kernel address restrictions. The cache `remove` path calls `free` even when lookup fails, relying on `free(NULL)`.

## Test/Build Signals
Build requires all enabled decoder headers and perf session APIs. Runtime signals include successful auxtrace info dispatch, valid AUX index round-trips, `--itrace` parsing for default and explicit periods, AUX sample size validation errors for invalid groups, and resolved address filters logged with numeric ranges.
