# Research: sources/linux/tools/testing/selftests/bpf/veristat.c

## Purpose
`veristat` is a userspace BPF verifier statistics collection, replay, and comparison tool. It loads BPF object programs, captures verifier metrics, formats results as tables or CSV, filters/sorts programs, compares two result sets, optionally dumps translated/JITed programs, and can preset global variables before load.

## Important APIs/data structures
- `struct env` stores command-line state, filters, stats arrays, output/sort specs, cgroup memory accounting paths, and dump mode.
- `enum stat_id`, `enum stat_variant`, `struct verif_stats`, `struct verif_stats_join`, and `struct stat_specs` define measurable fields and comparison variants.
- `struct filter`, `struct var_preset`, `struct field_access`, and `struct rvalue` implement name/stat filtering and global-variable assignments.
- Uses libbpf APIs such as `bpf_object__open_file`, program/map iteration, `bpf_program__clone`, `bpf_prog_get_info_by_fd`, `bpf_xdp_query`, BTF inspection, and map initial-value mutation.
- Uses libelf/GELF to recognize BPF ELF object files and cgroup v2 `memory.peak` for optional peak-memory stats.

## Control flow
`argp_parse` populates `env` from options such as `--emit`, `--sort`, `--compare`, `--replay`, `--filter`, `--set-global-vars`, and `--dump`. Normal mode collects object files, skips non-BPF inputs, opens each object, fixes maps and program metadata, clones each selected program with verifier logging enabled, parses the verifier log for metrics, and appends a `verif_stats` row. Replay/comparison modes read CSV rows, sort/join rows by file/program, apply filters, and render the selected stats.

## Dependencies
The tool depends on libbpf, libelf, BTF availability for some fixups, kernel BPF program-load support, bpftool for dump modes, cgroup v2 for memory metrics, and stable verifier log lines for stats parsing. It also uses pthread/sched/sysinfo headers and standard GNU interfaces.

## Integration points
It integrates with BPF CI and developer workflows as a verifier-performance monitor. `veristat.cfg` supplies a curated object-name filter list. The tool understands selftest-style BPF objects, struct-ops maps, freplace programs with inferable context types, and CSV output that can be compared in later runs.

## Risks
- Verifier stats are parsed from text logs, so kernel log format changes can silently lose metrics.
- Freplace program-type guessing is heuristic and can choose the wrong type for ambiguous or noncanonical context names.
- Memory accounting depends on being able to create and move into a cgroup v2 child.
- Loading arbitrary BPF objects may have map, kfunc, attach-type, or kernel-feature assumptions not modeled by the fixups.
- `system`/`popen` dump paths rely on `bpftool` in `PATH`.

## Test/build signals
Build signal is a successful BPF selftests build linking libbpf, libelf, and math/standard libraries. Runtime signals include successful CSV/table output for BPF objects, meaningful verifier metrics (`duration`, `insns`, `states`, stack, JIT size), correct filtering/sorting, and stable compare/replay behavior over saved CSV files.
