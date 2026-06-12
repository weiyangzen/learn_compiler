# Research: sources/linux/tools/bpf/bpftool/btf.c

## Purpose
This file implements the `bpftool btf` command family. It lists BTF objects, shows BTF object metadata and references, and dumps BTF from maps, programs, kernel IDs, or files in raw or C-header form.

## Important APIs/Data Structures
Important constants include `KFUNC_DECL_TAG`, `FASTCALL_DECL_TAG`, `MAX_ROOT_IDS`, and `MAX_BTF_FILES`. `btf_kind_str` maps BTF kinds to display strings. `sort_datum` supports stable sorted C dumps. Helper paths include `dump_btf_type()`, `dump_btf_raw()`, `dump_btf_c()`, `merge_btf_files()`, `build_btf_tables()`, `show_btf()`, `do_dump()`, and `do_show()`.

## Control Flow
`do_btf()` dispatches to `show/list`, `dump`, or `help`. `do_show()` optionally parses `id`, builds hashmaps from BTF IDs to referencing program/map IDs, builds process refs, then iterates kernel BTF IDs or shows one object. `do_dump()` parses source specifiers (`map`, `prog`, `id`, `file`), optional `format`, `root_id`, and `unsorted`, loads split/base BTF when needed, validates root IDs, and emits raw JSON/plain metadata or C syntax.

## Dependencies
The file depends on libbpf BTF APIs, BPF syscalls through libbpf, hashmaps, JSON writer helpers, bpftool common parsing helpers, optional global `base_btf`, and kernel BTF availability for ID/file paths. C-format dumping uses `btf_dump`.

## Integration Points
It plugs into bpftool's command table through `do_btf()`. It shares global output mode (`json_output`, `json_wtr`), object-reference tables, map/program parsers, and help macros from `main.h`/common code. It supports `bpftool btf dump file ...` used by the Makefile to generate `vmlinux.h`.

## Risks
Kernel support varies; ID iteration and kernel BTF lookup can fail on older kernels. Multiple split BTF file merging requires a valid base BTF, and missing base detection can produce confusing load errors. C dump does not support JSON mode. Sorting tries to improve stability but can affect output order expected by tests.

## Test/Build Signals
Build success requires libbpf headers that expose all referenced BTF kinds and helpers. Runtime signals include `bpftool btf show`, `bpftool btf show id N`, `bpftool btf dump id N format raw`, `format c`, map key/value dumps, file dumps, and multiple-file merge behavior.
