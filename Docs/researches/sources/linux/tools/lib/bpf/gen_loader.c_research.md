# Research: sources/linux/tools/lib/bpf/gen_loader.c

## Purpose

`gen_loader.c` generates an embedded BPF loader program and its data blob. Instead of directly performing BPF syscalls from userspace, libbpf can encode BTF loading, map creation, map updates, program loads, relocations, FD cleanup, and result export into a BPF program that calls kernel helpers such as `sys_bpf`, `sys_close`, `btf_find_by_name_kind`, and `kallsyms_lookup_name`.

## Important APIs/Data Structures

- Lifecycle: `bpf_gen__init()`, `bpf_gen__finish()`, and `bpf_gen__free()`.
- Object generation: `bpf_gen__load_btf()`, `bpf_gen__map_create()`, `bpf_gen__prog_load()`, `bpf_gen__map_update_elem()`, `bpf_gen__populate_outer_map()`, and `bpf_gen__map_freeze()`.
- Relocation recording: `bpf_gen__record_attach_target()`, `bpf_gen__record_extern()`, and `bpf_gen__record_relo_core()`.
- `struct loader_stack` defines loader-program stack storage for a BTF FD, an inner-map FD, and program FDs.
- `struct bpf_gen` is defined in included internals and holds instruction/data buffers, offsets, counts, options, recorded relocations, ksym descriptors, cleanup label, endian mode, hash offsets, and errors.
- `struct ksym_relo_desc` and `struct ksym_desc` describe pending extern/kfunc relocations and reusable symbol lookup state.

## Control Flow

`bpf_gen__init()` reserves a data-area FD array, emits loader prologue instructions, clears its stack, jumps over cleanup code, records a cleanup label, emits cleanup logic for program/map FDs, and optionally emits signature-check code. Buffer growth is handled by `realloc_insn_buf()` and `realloc_data_buf()`, while `emit()` appends BPF instructions and `add_data()` appends 8-byte-aligned blob records.

Generation helpers build target-endian `union bpf_attr` records in the data blob, emit relative pointer stores into those attrs, call `emit_sys_bpf()`, optionally log with `trace_printk`, check errors through branches back to cleanup, and save resulting FDs into stack or blob slots. `bpf_gen__finish()` closes temporary BTF FD state, copies final program and map FDs into `struct bpf_loader_ctx`, emits success exit, optionally computes a SHA256 signature over the data blob, and exposes generated instruction/data buffers through `gen_loader_opts`.

`bpf_gen__prog_load()` is the most complex path. It appends license, instructions, func info, line info, and CO-RE relos; endian-swaps blobs if needed; fills `BPF_PROG_LOAD` attributes; resolves recorded attach targets; emits extern/kfunc relocations against the instruction blob; performs the program load; cleans temporary module BTF FDs; and records the resulting program FD.

Extern relocation paths distinguish kfunc call relocations, BTF-typed ksym LDIMM64 relocations, and typeless kallsyms lookups. They reuse previous lookups by name/kind/instruction form, handle weak symbols by zeroing instruction fields on lookup failure, clear pseudo-BTF source-register flags when needed, and close temporary BTF object FDs after load.

## Dependencies

The file depends on BPF instruction macros, syscall command definitions, BTF attach-target helpers, libbpf internals, SHA256 helpers, skeleton-loader ABI structs from `skel_internal.h`, `bpf_gen_internal.h`, endian conversion helpers, and the local `hashmap.h` include. It assumes helper availability in the generated loader environment and uses target-endian conversion for embedded attrs and instruction blobs.

## Integration Points

This is an implementation backend for libbpf skeleton/object loading flows that support generated loaders. It integrates with map creation, BTF loading, program loading, CO-RE relocation recording, external ksym/kfunc relocation, attach target discovery, loader context output, and optional data-blob signature validation.

## Risks

Instruction offsets and branch displacements are hand-calculated and must stay within signed 16-bit jump ranges. Fixed limits (`MAX_USED_MAPS`, `MAX_USED_PROGS`, `MAX_KFUNC_DESCS`) can reject large objects. Endian swapping must be applied consistently to attrs, instruction blobs, func/line info, and CO-RE records. Cleanup must close all temporary FDs without closing final exported FDs too early. Weak relocation behavior must produce verifier-safe zeroed instructions and clear pseudo flags. Buffer ownership transfers to options on success but is freed by `bpf_gen__free()` otherwise.

## Test/Build Signals

Build signals include successful libbpf compilation with loader internals and generated-loader options. Runtime signals include skeleton selftests using generated loaders for BTF load, inner and outer maps, map initialization from user/kernel memory, program load logs, attach target discovery, kfunc and ksym extern relocations, CO-RE relos, weak externs, endian-swapped targets, hash/signature mode, cleanup-on-error, and objects near map/program/kfunc limits.
