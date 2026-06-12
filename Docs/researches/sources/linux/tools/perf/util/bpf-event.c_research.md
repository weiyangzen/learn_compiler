# Research: sources/linux/tools/perf/util/bpf-event.c

## Purpose
Handles perf sideband and synthesized events for BPF programs. It captures BPF program metadata, BTF data, JIT symbols, BPF load/unload events, and optional BPF metadata records for later reporting and annotation.

## Important APIs/Data Structures
Public APIs include `machine__process_bpf()`, `perf_event__synthesize_bpf_events()`, `perf_event__synthesize_final_bpf_metadata()`, `evlist__add_bpf_sb_event()`, `__bpf_event__print_bpf_prog_info()`, and `bpf_metadata_free()`. Important internal structures include `bpf_metadata_map`, `format_btf_ctx`, `bpf_metadata_final_ctx`, and `kallsyms_parse`.

## Control Flow
Sideband event processing routes `PERF_BPF_EVENT_PROG_LOAD` through `machine__process_bpf_event_load()`, which marks kernel maps as BPF program-info DSOs. Synthesis iterates kernel BPF program ids, gets each fd, linearizes `bpf_prog_info`, loads BTF when available, emits `PERF_RECORD_KSYMBOL` for each JITed subprogram, emits `PERF_RECORD_BPF_EVENT`, stores program info in `perf_env`, and optionally emits metadata records found in `.rodata` BTF variables with the `bpf_metadata_` prefix. It also parses kallsyms for BPF trampolines and dispatchers.

## Dependencies
It depends on libbpf, BTF APIs, Linux BPF/perf event ABIs, perf env/session/machine/map/symbol helpers, kallsyms parsing, and `bpf-utils.c` for linearized program info.

## Integration Points
Perf record uses synthesis to place BPF symbols and program info into perf.data. Perf report/script use `machine__process_bpf()` and env lookups to connect JIT addresses to BPF program info. Sideband dummy events are added by `evlist__add_bpf_sb_event()`.

## Risks
Kernel feature and permission availability vary; program enumeration can fail with old kernels or insufficient privilege. Metadata support is conditional on libbpf string-emission support. Duplicate BPF info insertions are ignored, so sideband and synthesized paths must tolerate races. Program info arrays must have matching subprogram counts or synthesis aborts.

## Test/Build Signals
Build requires `HAVE_LIBBPF_SUPPORT` and, for metadata strings, libbpf with string dump support. Runtime signals include synthesized `PERF_RECORD_KSYMBOL` entries for JITed BPF programs, inserted `bpf_prog_info_node` records in `perf_env`, and readable printed BPF program info with subprogram names and addresses.
