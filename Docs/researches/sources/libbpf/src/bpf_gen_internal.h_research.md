# Research: sources/libbpf/src/bpf_gen_internal.h

Source group: `group-004753-2c1ff2d7c271`
Grouped report: `Docs/researches/groups/group-004753-2c1ff2d7c271_research.md`

## `sources/libbpf/src/bpf_gen_internal.h`
- Purpose: internal declarations for libbpf’s BPF “generator” path, which appears to build loader state and emitted data/instruction streams for maps, programs, BTF, relocations, and extern/ksym handling.
- Important symbols/configuration: `struct ksym_relo_desc` records pending extern/kernel-symbol relocations with metadata like `kind`, instruction index, weak/typeless status, and whether the reference is `ld64`. `struct ksym_desc` stores resolved symbol information. `struct bpf_gen` is the main mutable generation context.
- `struct bpf_gen` contents: tracks output buffers (`data_start/cur`, `insn_start/cur`), endian swapping state, cleanup label, object counts, log level, error state, collected ksym relocations, CO-RE relocations, attach target metadata, symbol table, fd-array tracking, and `hash_insn_offset[SHA256_DWORD_SIZE]` likely related to exclusion-program hash handling.
- Declared workflow entry points: `bpf_gen__init`, `bpf_gen__finish`, `bpf_gen__free`, plus specialized emit/record operations such as `bpf_gen__load_btf`, `bpf_gen__map_create`, `bpf_gen__prog_load`, `bpf_gen__map_update_elem`, `bpf_gen__map_freeze`, `bpf_gen__record_attach_target`, `bpf_gen__record_extern`, `bpf_gen__record_relo_core`, and `bpf_gen__populate_outer_map`.
- Dependencies/integration role: includes public `bpf.h` and internal `libbpf_internal.h`, so it sits behind the public API. The visible fields suggest integration with CO-RE relocation handling, BTF/program/map creation flows, and generated loader code rather than direct syscall wrappers.
- Risks: purely internal stateful interface; misuse would likely corrupt generated instruction/data layouts. Several fields imply tight coupling to external definitions not shown here (`gen_loader_opts`, `bpf_core_relo`, `SHA256_DWORD_SIZE`), so understanding requires adjacent implementation files.
- Study notes: this header is useful mainly as a map of generator responsibilities and state shape. The presence of both relocation arrays and attach-target tracking suggests the generator is producing a self-contained loader or replayable initialization sequence, not just storing metadata.
