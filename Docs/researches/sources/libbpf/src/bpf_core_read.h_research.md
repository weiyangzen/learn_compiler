# Research: sources/libbpf/src/bpf_core_read.h

Source group: `group-004753-2c1ff2d7c271`
Grouped report: `Docs/researches/groups/group-004753-2c1ff2d7c271_research.md`

## `sources/libbpf/src/bpf_core_read.h`
- Purpose: macro toolkit for CO-RE (Compile Once, Run Everywhere) field/type/enum relocations and relocatable reads from kernel or user memory in BPF programs.
- Important symbols/configuration: enums `bpf_field_info_kind`, `bpf_type_id_kind`, `bpf_type_info_kind`, and `bpf_enum_value_kind` define relocation/query kinds for compiler builtins like `__builtin_preserve_field_info`, `__builtin_btf_type_id`, `__builtin_preserve_type_info`, and `__builtin_preserve_enum_value`.
- Core user-facing macros: `bpf_core_field_exists/size/offset`, `bpf_core_type_id_local/kernel`, `bpf_core_type_exists/matches/size`, `bpf_core_enum_value_exists/value`, `bpf_core_read`, `bpf_core_read_user`, `bpf_core_read_str`, `bpf_core_cast`, and the higher-level pointer-chasing helpers `BPF_CORE_READ*` / `BPF_PROBE_READ*`.
- Bitfield handling: `BPF_CORE_READ_BITFIELD_PROBED`, `BPF_CORE_READ_BITFIELD`, and `BPF_CORE_WRITE_BITFIELD` abstract relocatable extraction/update of bitfields, including endian-sensitive probe reads and signedness-aware shift logic using relocation metadata.
- Compiler-specific branching: the header differentiates Clang vs GCC for type/field reference preservation because builtin parsing and optimization differ. It also conditionally uses `__typeof_unqual__` on sufficiently new Clang/GCC to avoid qualification issues in generated types.
- Metaprogramming structure: the `___narg`, `___last`, `___nolast`, `___arrow`, `___type`, `___read_ptrs`, and `___core_read` macro families implement variadic pointer chasing up to nine accessors. This is the macro engine behind expressions like `BPF_CORE_READ(s, a.b.c, d.e, f, g)`.
- Dependencies/integration role: includes `bpf_helpers.h` and assumes BPF helper availability such as `bpf_probe_read_kernel`, `bpf_probe_read_user`, and their string variants. The relocations emitted here are later interpreted by libbpf during object loading.
- Risks: heavily compiler- and verifier-dependent; small syntax/type mistakes can produce hard-to-debug relocation or verifier errors. `BPF_CORE_READ_USER*` still requires kernel/UAPI BTF-visible source types, which is easy to misunderstand. Macro expansion is complex, so debugging generated access chains usually requires reducing to simpler `*_INTO` or single-step reads.
- Study notes: separate the header mentally into three layers: relocation-query primitives, bitfield utilities, and ergonomic pointer-chasing read macros. The comments around `bpf_core_read()` and `BPF_CORE_READ()` are the key explanation of the CO-RE relocation model.
