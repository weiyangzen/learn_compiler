# Research: sources/libbpf/src/relo_core.c

Source group: `group-004758-d525f6d257c1`
Grouped report: `Docs/researches/groups/group-004758-d525f6d257c1_research.md`

## `sources/libbpf/src/relo_core.c`
Purpose: implements libbpf CO-RE relocation parsing, target matching, relocation value calculation, and instruction patching for field-, type-, and enum-value-based relocations against BTF.

- Important symbols: `bpf_core_parse_spec()` parses accessor strings into `bpf_core_spec`; `__bpf_core_types_are_compat()` and `__bpf_core_types_match()` define compatibility/matching rules; `bpf_core_spec_match()` resolves a local spec against a target type; `bpf_core_calc_relo_insn()` drives candidate evaluation and ambiguity detection; `bpf_core_patch_insn()` rewrites BPF instructions or poisons them; `bpf_core_format_spec()` renders debug strings.
- Key logic/configuration: handles flexible arrays via `is_flex_arr()`, strips typedef/modifier layers with `skip_mods_and_typedefs()`, distinguishes relocation classes with `core_relo_is_*()`, and treats `BPF_CORE_TYPE_ID_LOCAL` specially without candidate search. Field relocation can adjust memory access width when safe for pointers or unsigned ints.
- Dependencies: BTF helpers (`btf_type_by_id`, `btf_array`, `btf_members`, `btf_resolve_size`, etc.), BPF instruction encoding macros, libbpf/kernel logging macros, and data structures from `relo_core.h`.
- Integration role: this is the core ABI-relevant relocation engine used when adapting compiled BPF bytecode to target kernel type layouts at load time.
- Risks: recursion depth limits can reject deeply nested types; ambiguous multi-candidate matches hard-fail; bitfield handling is intentionally conservative and may poison instructions; field mem-size rewriting is only safe for narrow cases; anonymous-type support is restricted.
- Study notes: the file is organized as a pipeline: parse local spec -> match target candidates -> calculate original/new relocation values -> patch or poison instructions. The large comments around spec parsing and candidate search are the best guide to intended semantics.
