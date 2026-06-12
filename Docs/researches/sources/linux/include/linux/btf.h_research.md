# Research: sources/linux/include/linux/btf.h

## Purpose
Defines the in-kernel BPF Type Format interface: BTF object lifetime, type inspection helpers, kfunc metadata flags, ID-set lookup helpers, BTF display APIs, and BPF-verifier integration hooks.

## Important APIs/Data Structures
Key structures include opaque `struct btf`, `struct btf_kfunc_id_set`, `struct btf_id_dtor_kfunc`, `struct btf_struct_meta`, `struct btf_field_iter`, and field descriptors. APIs cover file descriptors, info queries, type lookup/resolution, display formatting, kfunc registration, destructor kfuncs, struct metadata, and context-type validation. Inline helpers classify BTF kinds and access trailing type payloads.

## Control Flow
Most functions are declarations. Inline helpers decode `btf_type->info`, walk type payload arrays, and binary-search sorted ID sets. `CONFIG_BPF_SYSCALL` gates real BTF operations versus stubs returning unsupported or neutral values.

## Dependencies
Includes `linux/types.h`, `linux/bpfptr.h`, `linux/bsearch.h`, `linux/btf_ids.h`, and UAPI BTF/BPF headers.

## Integration Points
Used by BPF syscall handling, verifier type checking, kfunc policy, BTF pretty printers, module BTF, struct_ops, and generated BTF ID tables.

## Risks
Type-kind helpers assume valid BTF memory layout. ID-set containment assumes sorted IDs. Feature-disabled stubs can silently disable behavior, so callers must handle `NULL`, `false`, or `-EOPNOTSUPP`.

## Test/Build Signals
Build coverage depends on BPF and BTF configs. Tests should cover BTF load/query, type resolution, kfunc allow lists, verifier context checks, enum64 handling, and no-BPF configuration stubs.
