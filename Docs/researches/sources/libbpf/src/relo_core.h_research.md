# Research: sources/libbpf/src/relo_core.h

Source group: `group-004758-d525f6d257c1`
Grouped report: `Docs/researches/groups/group-004758-d525f6d257c1_research.md`

## `sources/libbpf/src/relo_core.h`
Purpose: declares the public/internal data structures and APIs for CO-RE relocation handling shared by libbpf components.

- Important symbols: `struct bpf_core_accessor`, `struct bpf_core_spec`, `struct bpf_core_relo_res`, `struct bpf_core_cand`, `struct bpf_core_cand_list`; `BPF_CORE_SPEC_MAX_LEN` caps accessor depth at 64.
- Key API surface: type compatibility/match helpers, `bpf_core_calc_relo_insn()`, `bpf_core_patch_insn()`, `bpf_core_parse_spec()`, and `bpf_core_format_spec()`.
- Dependencies: Linux BPF UAPI types and opaque `struct btf` references.
- Integration role: contracts the relocation engine state between parsing, candidate discovery, relocation computation, and instruction rewriting.
- Risks: structure layout is effectively part of libbpf’s internal ABI; `BPF_CORE_SPEC_MAX_LEN` is a hard limit that callers must respect; comments indicate `orig_sz/new_sz` are meaningful only for direct memory-access relocation forms.
- Study notes: `bpf_core_spec` stores both raw low-level access path and high-level semantic accessors, which explains why matching and formatting can operate at different levels.
