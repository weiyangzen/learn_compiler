# Research: sources/libbpf/src/bpf_prog_linfo.c

Source group: `group-004754-a728809ef301`
Grouped report: `Docs/researches/groups/group-004754-a728809ef301_research.md`

## `sources/libbpf/src/bpf_prog_linfo.c`
Purpose: small libbpf runtime utility for owning, validating, and searching BPF program line-info (`struct bpf_line_info`) and JITed-address-to-line mappings from `struct bpf_prog_info`.

Important symbols/configuration:
- `struct bpf_prog_linfo` stores copied snapshots of:
  - raw translated line info (`raw_linfo`)
  - raw JITed line info (`raw_jited_linfo`)
  - per-JIT-function line-info counts (`nr_jited_linfo_per_func`)
  - starting indices of each JITed function inside the line-info arrays (`jited_linfo_func_idx`)
  - record sizes and counts
- `dissect_jited_func()` is the core validator/index builder.
  - Assumes first JITed line-info address matches `ksym_func[0]`.
  - Walks the JITed line-info stream, splits it by function start address, verifies addresses strictly increase within a function, and sanity-checks prior function length against `ksym_len`.
- `bpf_prog_linfo__new()` copies info out of `bpf_prog_info`, validates minimal record sizes, and optionally builds JITed-function indexing if enough JIT metadata is present.
- `bpf_prog_linfo__lfind()` performs linear search by translated instruction offset.
- `bpf_prog_linfo__lfind_addr_func()` performs linear search by JITed address within a selected JITed function.

Dependencies:
- Uses kernel UAPI types from `<linux/bpf.h>` and libbpf public/internal headers.
- Depends on `struct bpf_prog_info` fields being populated consistently by the kernel.
- Uses `offsetof(struct bpf_line_info, file_name_off)` as the minimum safe readable prefix.

Integration role:
- This file gives libbpf a stable owned copy of kernel-provided line metadata and lookup helpers for symbolization/introspection features.
- It sits between raw `bpf_prog_info` retrieval and higher-level consumers that want source-line mapping for translated or JITed instructions.

Risks:
- Search is linear in line-info count; fine for occasional lookups, but not optimized for repeated large-scale queries.
- `bpf_prog_linfo__new()` returns a partially populated object when JIT metadata is missing or incomplete; callers must not assume JIT lookup support just because construction succeeded.
- Error reporting is coarse: the constructor collapses many failures to `EINVAL`, which simplifies API behavior but hides exact causes.
- Pointer arithmetic is done on `void *`, relying on compiler extensions accepted in libbpf’s build environment.
- Correctness depends on kernel ordering guarantees: JITed line-info addresses must start at function entry and increase monotonically within a function.

Study notes:
- The most important invariant is that translated line-info count and JITed line-info count match when JIT support is used.
- `jited_linfo_func_idx` plus `nr_jited_linfo_per_func` effectively creates a per-function slice view over flat arrays.
- Both find helpers return the last line-info record whose offset/address does not exceed the queried point.
