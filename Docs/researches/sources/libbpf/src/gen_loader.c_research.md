# Research: sources/libbpf/src/gen_loader.c

Source group: `group-004756-88e8a76a7d33`
Grouped report: `Docs/researches/groups/group-004756-88e8a76a7d33_research.md`

## `sources/libbpf/src/gen_loader.c`
Purpose: generates an in-kernel BPF “loader program” plus associated blob data that can create maps, load BTF/programs, apply relocations, populate maps, and return resulting FDs through a structured context.

Important symbols/configuration:
- `struct loader_stack` defines on-stack scratch state used by the generated loader (`btf_fd`, `inner_map_fd`, `prog_fd[]`).
- `struct bpf_gen` state is built up via `emit()`/`emit2()` and `add_data()` into instruction and data blobs.
- `bpf_gen__init()` emits prologue, stack zeroing, and a centralized cleanup/error path.
- `bpf_gen__load_btf()`, `bpf_gen__map_create()`, `bpf_gen__prog_load()`, `bpf_gen__map_update_elem()`, `bpf_gen__populate_outer_map()`, `bpf_gen__map_freeze()` each synthesize the corresponding syscall payloads and helper calls.
- Relocation machinery (`bpf_gen__record_extern()`, `emit_relos()`, `emit_relo_*()`) rewrites loader-side instruction blobs for typed/typeless ksyms and kfuncs.
- Optional signature logic (`emit_signature_match()`, `compute_sha_update_offsets()`) embeds a SHA-256 over the data blob into the generated loader.

Dependencies:
- Uses raw BPF instruction macros, libbpf hashing/SHA helpers, BTF helper naming, and skeleton/internal generator structures from `bpf_gen_internal.h` and `skel_internal.h`.
- Sensitive to target endianness via `tgt_endian()` and explicit bswap helpers for `bpf_attr`, insns, func/line/core relo info.

Integration role:
- Core of libbpf’s generated skeleton loader path: it serializes complex userspace loading logic into a self-contained BPF program that can execute kernel-side.

Risks:
- Instruction-offset math is critical; cleanup jumps and hash-patch offsets can fail with `-ERANGE` when branches exceed simm16 range.
- FD bookkeeping is capped (`MAX_USED_MAPS`, `MAX_USED_PROGS`, `MAX_KFUNC_DESCS`); large generated objects can exceed hardcoded limits.
- Relocation reuse logic is subtle: correctness depends on deduplicating by symbol identity and on properly closing module BTF FDs after program load.
- The generator mutates embedded blobs for target endian and relocation state; debugging failures requires tracking both host-side and target-side representations.

Study notes:
- Read as a code generator, not as direct loading logic. Most functions emit instructions that later perform the real work.
- The three key axes are blob layout, emitted helper/syscall sequences, and post-processing of relocations/hash placeholders.
