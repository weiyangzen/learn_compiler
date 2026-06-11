# Research: sources/libbpf/src/bpf.h

Source group: `group-004753-2c1ff2d7c271`
Grouped report: `Docs/researches/groups/group-004753-2c1ff2d7c271_research.md`

## `sources/libbpf/src/bpf.h`
- Purpose: public libbpf header declaring low-level BPF APIs and the option structs that map onto kernel `bpf()` operations. It is the contract layer consumed by applications and higher-level libbpf code.
- Important symbols/configuration: every extensible options struct starts with `size_t sz` and has a `...__last_field` macro for compatibility validation. Examples include `bpf_map_create_opts`, `bpf_prog_load_opts`, `bpf_btf_load_opts`, `bpf_link_create_opts`, `bpf_prog_query_opts`, `bpf_test_run_opts`, and newer token/stream/struct_ops option structs.
- Public API coverage: declares creation/loading (`bpf_map_create`, `bpf_prog_load`, `bpf_btf_load`), map operations, pin/get, attach/detach, link lifecycle, iterator creation, ID enumeration, FD lookup by ID, object info, raw tracepoints, program query/test run, stats, bind-map, token creation, stream reading, and struct_ops association.
- Documentation role: this header carries the user-facing behavior notes for several APIs, especially batch map operations, info queries, token creation, and stream reading. The comments clarify in/out parameters like `count`, error handling around `EFAULT`, and logging semantics such as `log_true_size`.
- Compatibility details: C++ handling is explicit for `bpf_enable_stats` because C-style enum forward declarations are not portable there. `union bpf_iter_link_info` and `enum bpf_stats_type` are forward-declared to tolerate older kernel headers.
- Dependencies/integration role: includes `linux/bpf.h` for kernel types and commands, plus `libbpf_common.h`/`libbpf_legacy.h` for export macros and compatibility definitions. `bpf.c` is the primary implementation peer for this header.
- Risks: this file defines ABI expectations for callers, so field ordering and type widths are critical. Some unions preserve legacy naming (`replace_prog_fd`/`replace_fd`, `prog_cnt`/`count`), which helps compatibility but can confuse users. Several APIs expose raw kernel semantics with minimal abstraction, so misuse of buffer lengths or flags can propagate directly to syscall failures.
- Study notes: treat the option structs as the canonical map of which kernel features libbpf exposes. Comparing each struct here with how `bpf.c` copies it into `union bpf_attr` is the fastest way to understand the libbpf low-level API surface.
