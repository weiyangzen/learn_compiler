# Research: sources/linux/kernel/bpf/preload/iterators/iterators.bpf.c

## Purpose
This BPF program source defines two iterator programs used by the preload module to print human-readable BPF map and program summaries into bpffs debug files.

## Important APIs/Data Structures
The file defines CO-RE-preserved minimal kernel structure views for `bpf_iter_meta`, `bpf_map`, `btf`, `bpf_prog_aux`, and `bpf_prog`. It declares ksym `bpf_map_sum_elem_count()`. Program sections are `SEC("iter/bpf_map")` function `dump_bpf_map()` and `SEC("iter/bpf_prog")` function `dump_bpf_prog()`. Helper `get_name()` resolves a BTF type name with fallback.

## Control Flow
`dump_bpf_map()` ignores terminal NULL map callbacks, prints a header on sequence number zero, and prints map id, name, max entries, and current element count. `dump_bpf_prog()` similarly prints a header and then prints program id, resolved function/name, attach function name, and destination program name. `get_name()` checks for missing BTF, reads a type pointer with `bpf_probe_read_kernel()`, bounds-checks the BTF string offset, and returns the string or fallback.

## Dependencies
The BPF source depends on libbpf helper headers, CO-RE field reads, BPF iterator contexts, `BPF_SEQ_PRINTF`, kernel BTF layout assumptions, and the registered `bpf_map_sum_elem_count` kfunc/ksym.

## Integration Points
The iterator Makefile compiles this file into endian-specific BPF objects, bpftool embeds them into lightweight skeleton headers, and the preload module loads and attaches them as `maps.debug` and `progs.debug`.

## Risks
The program uses minimal structure definitions that must stay compatible enough for CO-RE relocation. `dump_bpf_prog()` assumes `aux->func_info`, `aux->dst_prog`, and related fields are valid for printed programs; verifier or runtime changes may require additional NULL checks. Output format changes affect consumers of bpffs debug files.

## Test/Build Signals
Build signals include successful BPF compilation with CO-RE and skeleton generation. Runtime signals include iterator attach success, readable map/prog debug outputs, correct `cur_entries` totals, and verifier acceptance of BTF/kfunc references.
