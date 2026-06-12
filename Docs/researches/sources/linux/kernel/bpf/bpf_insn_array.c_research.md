# Research: sources/linux/kernel/bpf/bpf_insn_array.c

## Purpose
`bpf_insn_array.c` implements `BPF_MAP_TYPE_INSN_ARRAY`, a specialized map that records BPF instruction offsets and later resolves them into JIT instruction pointers. It acts as a jump-table-like structure for BPF programs and JITs.

## Important APIs/Data Structures
- `struct bpf_insn_array`: embeds `struct bpf_map`, `atomic_t used`, an `ips` pointer array, and flexible `struct bpf_insn_array_value` entries.
- `INSN_DELETED` marks translated offsets removed during verifier transformations.
- Map ops: `insn_array_alloc_check()`, `insn_array_alloc()`, `insn_array_free()`, `insn_array_lookup_elem()`, `insn_array_update_elem()`, `insn_array_check_btf()`, `insn_array_mem_usage()`, and `insn_array_map_direct_value_addr()`.
- Program lifecycle APIs: `bpf_insn_array_init()`, `bpf_insn_array_ready()`, `bpf_insn_array_release()`, `bpf_insn_array_adjust()`, `bpf_insn_array_adjust_after_remove()`, and `bpf_prog_update_insn_ptrs()`.

## Control Flow
Map creation validates fixed key and value sizes and no creation flags, allocates one block for values plus instruction pointers, initializes map attributes, and marks it read-only to BPF programs. Userspace updates may set only `orig_off`; `jitted_off` and `xlated_off` must be zero on update.

Before a program uses the map, `bpf_insn_array_init()` requires the map to be frozen, validates original offsets against the program and multi-instruction immediates, enforces single-program use with `atomic_xchg()`, and copies original offsets to translated offsets. Verifier transformations adjust translated offsets as instructions are inserted or removed. JITs call `bpf_prog_update_insn_ptrs()` with translated-to-jitted offsets and image base, which fills `jitted_off` and `ips`.

## Dependencies
- BPF map core, freeze mutex, BTF key/value validation, and `bpf_array_get_next_key()`.
- BPF verifier/JIT program structures including `prog->insnsi`, `prog->aux->used_maps`, `subprog_start`, and JIT offset tables.

## Integration Points
- Built with `CONFIG_BPF_SYSCALL`.
- Direct-value address returns the `ips` array so BPF sees the map as a jump table.
- JIT backends must call `bpf_prog_update_insn_ptrs()` after image generation for maps used by a program.

## Risks
- Offsets must never point into the second half of `ldimm64`; `valid_offsets()` rejects that.
- The map is single-use while initialized; missing `bpf_insn_array_release()` leaves it busy.
- `bpf_insn_array_ready()` fails if any non-deleted entry lacks a resolved instruction pointer.

## Test/Build Signals
- Tests should cover create validation, update validation, frozen requirement, invalid offsets, single-use busy behavior, insert/remove offset adjustment, JIT pointer update, ready checks, and direct-value address bounds.
- BTF tests should verify i32 key and i64 value requirements.
