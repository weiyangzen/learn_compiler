# Research: sources/linux/tools/lib/bpf/btf.c

## Purpose

`btf.c` is libbpf's implementation for BPF Type Format handling. It parses raw and ELF `.BTF` data, maintains base and split BTF objects, serializes BTF with native or target endianness, loads BTF into the kernel, builds and mutates BTF type graphs, parses `.BTF.ext`, deduplicates types and strings, loads vmlinux/module BTF, distills split-BTF bases, relocates split BTF, and permutes type IDs.

## Important APIs and Data Structures

- `struct btf` is the central object. It owns or references raw BTF data, parsed header fields, type data, type-offset index, base-BTF linkage, string storage, optional kind layout data, cached raw-data variants, file descriptor state, pointer-size state, and mutability flags.
- `layouts[NR_BTF_KINDS]` describes per-kind payload sizing for known BTF kinds and supports optional kind-layout emission/parsing for future kinds.
- Creation and parsing APIs include `btf__new()`, `btf__new_split()`, `btf__new_empty()`, `btf__new_empty_split()`, `btf__new_empty_opts()`, `btf__parse()`, `btf__parse_split()`, `btf__parse_elf()`, `btf__parse_raw()`, and split variants.
- Lookup and inspection APIs include `btf__type_cnt()`, `btf__base_btf()`, `btf__type_by_id()`, `btf__find_by_name()`, `btf__find_by_name_kind()`, `btf__str_by_offset()`, `btf__name_by_offset()`, `btf__resolve_size()`, `btf__resolve_type()`, and `btf__align_of()`.
- Mutation APIs include `btf__add_str()`, `btf__add_type()`, `btf__add_btf()`, `btf__add_int()`, `btf__add_float()`, `btf__add_ptr()`, `btf__add_array()`, `btf__add_struct()`, `btf__add_union()`, `btf__add_field()`, enum/enum64 additions, typedef/modifier/tag additions, function/prototype additions, variable/datasection additions, and declaration-attribute additions.
- Kernel and raw-data APIs include `btf__load_into_kernel()`, internal `btf_load_into_kernel()`, `btf__fd()`, `btf__set_fd()`, `btf__raw_data()`, `btf_get_from_fd()`, and `btf_load_from_kernel()`.
- `.BTF.ext` support is centered on `struct btf_ext`, `btf_ext__new()`, `btf_ext__free()`, `btf_ext__raw_data()`, `btf_ext_visit_type_ids()`, and `btf_ext_visit_str_offs()`.
- Deduplication uses `struct btf_dedup`, canonical type maps, hypothetical graph maps, a hash map of canonical candidates, and a temporary `strset`.
- Split-BTF robustness uses `struct btf_distill`, `btf__distill_base()`, `btf_set_base_btf()`, `btf__relocate()`, and `btf__permute()`.

## Control Flow

Raw construction flows through `btf_new()`: allocate/copy or mmap raw bytes, parse the header, set pointers into type and string sections, validate strings, parse optional kind layout, iterate the type section building `type_offs`, run a light sanity check over string offsets and referenced type IDs, and detect sorted names for faster lookup.

ELF parsing opens the file with libelf, finds `.BTF`, `.BTF.ext`, and optional `.BTF.base`, creates a distilled-base object if present, parses split BTF against that or the caller's base, relocates when both embedded and external bases exist, sets pointer size from ELF class, and optionally parses `.BTF.ext`.

Mutation first calls `btf_ensure_modifiable()`. That splits the contiguous raw representation into independently owned type, string, and layout regions, builds a `strset` index, forbids modification when unknown nonzero header extension bytes are present, and invalidates cached raw data. Add APIs then append kind-specific records, update `hdr.type_len`, `hdr.str_len`, `layout_off`, `str_off`, `nr_types`, and the type-offset index.

Raw-data export reverses that split representation in `btf_get_raw_data()`: copy the header, types, optional layout, and strings into one blob, byte-swap header/type/layout records when target endianness differs, and cache the native or swapped representation for future calls.

Deduplication runs seven ordered passes through `btf__dedup()`: prepare base-BTF canonical state, deduplicate strings, deduplicate primitives, deduplicate structs/unions/typedefs by structural graph equivalence, resolve remaining unambiguous forward declarations, deduplicate reference types after referenced IDs stabilize, compact canonical types, and remap all remaining BTF and optional `.BTF.ext` references.

Kernel loading serializes native raw BTF, calls `bpf_btf_load()`, retries with verifier logs if needed, grows the log buffer on `ENOSPC`, and stores the resulting BTF FD. Kernel retrieval opens BTF by ID, queries `bpf_btf_get_info_by_fd()`, resizes the buffer if needed, and parses the returned raw data.

## Dependencies

This file depends on libc/POSIX facilities for memory, files, mmap, endianness, utsname, and errno; libelf/GELF for ELF section discovery; kernel UAPI headers for BTF and BPF record layouts; and libbpf internals such as `bpf.h`, `libbpf.h`, `libbpf_internal.h`, `hashmap.h`, `strset.h`, `btf_field_iter`, relocation helpers, logging helpers, option validation, and BPF syscalls.

It also depends on filesystem conventions such as `/sys/kernel/btf/vmlinux`, `/sys/kernel/btf/<module>`, and fallback vmlinux paths under `/boot`, `/lib/modules`, `/usr/lib/modules`, and `/usr/lib/debug`.

## Integration Points

`btf.c` is the implementation behind the public declarations and inline helpers in `btf.h`. It integrates with libbpf object loading by parsing `.BTF`/`.BTF.ext`, preparing metadata for CO-RE relocation and function/line info, and loading validated BTF into the kernel.

Split BTF integrates module BTF with a vmlinux base through base type/string offsets, `btf__parse_split()`, `btf__load_module_btf()`, `btf__distill_base()`, and `btf__relocate()`. Deduplication integrates with optional `.BTF.ext` by visiting and rewriting type IDs and string offsets there as the main `.BTF` is compacted.

The mutation APIs provide a programmatic BTF builder for other libbpf components and tools. The raw-data APIs bridge this in-memory model back to kernel syscalls, ELF emission, and compatibility aliases such as `btf__get_raw_data()` and `libbpf_find_kernel_btf()`.

## Risks

Type-section parsing relies on exact per-kind payload sizes, `vlen`, alignment, and optional layout metadata for unknown kinds; mistakes can desynchronize the type iterator and corrupt all later type IDs. Endianness handling is subtle because type base fields and payload fields must be swapped in different orders depending on parse versus serialization.

Split BTF has two coordinate systems for type IDs and string offsets. Any incorrect `start_id`, `start_str_off`, base ownership, or relocation adjustment can silently point split types at the wrong base types or strings.

Mutation invalidates raw-data caches and can reallocate type data, so saved pointers into `types_data` become stale. Several builder APIs assume follow-up calls target the last type added, such as fields after a struct/union or parameters after a function prototype.

Deduplication modifies BTF in place and explicitly warns that errors can leave type/string data unusable. The graph-equivalence logic has depth limits, special handling for forward declarations, and different rules for immutable base BTF, making regressions hard to detect with only small fixtures.

Kernel loading behavior depends on kernel verifier acceptance, BPF token options, log-buffer sizing, and target-kernel BTF support. Search paths for vmlinux BTF are host-specific.

## Test and Build Signals

Build signals include successful compilation with libelf, kernel UAPI BTF/BPF definitions, and libbpf internal helpers such as `btf_field_iter`, `hashmap`, and `strset`. Cross-endian builds should exercise both native and swapped serialization paths.

Runtime test signals include parsing valid raw and ELF BTF, rejecting malformed headers/sections/type references/string offsets, preserving base/split type lookup, exporting byte-for-byte usable raw data, successfully loading BTF into kernels that support it, and producing useful verifier logs on failures.

Mutation tests should cover every `btf__add_*()` path, last-type sequencing constraints, forward references, string deduplication, raw-data invalidation, and copy/append rollback behavior in `btf__add_btf()`. Dedup tests should cover duplicate primitives, recursive structs, typedefs, arrays, function prototypes, enum64, forward-declaration resolution, split-BTF bases, forced hash collisions, and `.BTF.ext` string/type remapping.

