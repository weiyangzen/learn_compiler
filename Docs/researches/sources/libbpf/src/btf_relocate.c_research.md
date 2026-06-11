# Research: sources/libbpf/src/btf_relocate.c

Source group: `group-004756-88e8a76a7d33`
Grouped report: `Docs/researches/groups/group-004756-88e8a76a7d33_research.md`

## `sources/libbpf/src/btf_relocate.c`
Purpose: relocates split BTF built against a distilled base BTF so it instead references a real base BTF, rewriting both type IDs and string offsets.

Important symbols/configuration:
- `struct btf_relocate` stores the working context: source BTF, distilled base BTF, destination base BTF, type/string counts, and mapping tables (`id_map`, `str_map`).
- `btf_relocate()` is the public entry point. It validates distilled base BTF, builds ID/string maps, rewrites split-BTF IDs/strings, then swaps the base BTF pointer.
- `btf_relocate_map_distilled_base()` is the main matching algorithm: sort distilled types by `<name,size>`, scan real base types, and assign compatible matches.
- `BTF_IS_EMBEDDED` is a temporary sentinel marking distilled base composites that are embedded inside split composites and therefore require size-compatible relocation.
- `btf_field_iter_*` helpers are used to generically rewrite all embedded IDs/strings.

Dependencies:
- Uses `btf_iter.c` iteration API, BTF accessors/macros, and either kernel or userspace shims depending on `__KERNEL__`.
- Relies on exact BTF kind compatibility rules, especially for fwds, enums vs enum64, and struct/union matching.

Integration role:
- Supports ABI-sensitive BTF portability where split BTF must be rebound from a minimal “distilled” type universe to an actual base BTF on the target system.

Risks:
- Matching is primarily name-based with selective size disambiguation; ambiguous duplicate named composites in base BTF can make relocation fail intentionally.
- Embedded composite handling is subtle: size checks are enforced only in specific embedding cases, so incorrect marking would break layout safety.
- Error path in `btf_relocate_rewrite_strs()` logs `btf__str_by_offset(..., off)` when `off` is still zero, which looks suspicious for diagnostics quality.

Study notes:
- The key concept is separation of distilled base types from split types, then remapping both namespaces.
- Read `btf_relocate_map_distilled_base()` first; the rest is mostly validation and mechanical rewrite.
