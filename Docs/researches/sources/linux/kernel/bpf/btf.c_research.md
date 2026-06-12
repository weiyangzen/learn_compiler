# Research: sources/linux/kernel/bpf/btf.c

## Purpose

`btf.c` is the kernel-side implementation of BPF Type Format ingestion, verification, lookup, display, verifier integration, module BTF handling, kfunc registration, BPF CO-RE candidate matching, and struct-ops registration support. It turns raw `.BTF` blobs from userspace, vmlinux, or modules into reference-counted `struct btf` objects with indexed types, resolved type metadata, string access, optional split-BTF base linkage, and globally discoverable IDs.

The file is also a policy point. It validates BTF type graph shape, enforces type/member layout rules, translates BTF function prototypes into verifier argument expectations, constrains typed kernel pointers and special map-value fields, and guards kfunc availability by program hook.

## Important APIs and Data Structures

- `struct btf`: central object containing raw BTF data, parsed type pointers, resolved IDs/sizes, strings, object ID, refcount, optional `base_btf`, module/vmlinux identity, kfunc/dtor tables, struct metadata, struct-ops descriptors, layout data, and split-BTF relocation map.
- `struct btf_verifier_env`: parse/verification context, including `struct bpf_verifier_log`, DFS visit state, resolve stack, current phase, and resolve mode.
- `struct btf_kind_operations`: per-kind vtable for metadata validation, graph resolution, member layout checks, logging, and object display. `kind_ops[]` maps BTF kinds such as INT, PTR, ARRAY, STRUCT/UNION, FUNC, VAR, DATASEC, FLOAT, DECL_TAG, TYPE_TAG, and ENUM64 to implementations.
- Global registry: `DEFINE_IDR(btf_idr)` plus `btf_idr_lock` publishes BTF objects by ID; `btf_alloc_id()`, `btf_free_id()`, `btf_get_fd_by_id()`, and fd release paths maintain lifetime.
- Type lookup helpers: `btf_type_by_id()`, `btf_str_by_offset()`, `btf_name_by_offset()`, `btf_find_by_name_kind()`, `bpf_find_btf_id()`, `btf_type_skip_modifiers()`, `btf_type_id_size()`, and `btf_resolve_size()`.
- Public parse/access surfaces: `btf_new_fd()`, `btf_get_by_fd()`, `btf_get_info_by_fd()`, `btf_parse_vmlinux()`, module BTF notifier paths, `btf_ctx_access()`, `btf_struct_access()`, `btf_prepare_func_args()`, `btf_check_type_match()`, and `bpf_core_apply()`.
- Special field metadata: `btf_parse_fields()` and `btf_check_and_fixup_fields()` discover and validate BPF-specific fields such as spin locks, timers, workqueues, graph roots/nodes, refcount, kptrs, percpu kptrs, and uptrs.
- kfunc tables: `struct btf_kfunc_set_tab`, `struct btf_id_dtor_kfunc_tab`, hook enum `btf_kfunc_hook`, and registration APIs `register_btf_kfunc_id_set()`, `register_btf_fmodret_id_set()`, and `register_btf_id_dtor_kfuncs()`.
- CO-RE cache: `struct bpf_cand_cache`, `vmlinux_cand_cache`, `module_cand_cache`, and candidate search helpers feed `bpf_core_apply()`.

## Control Flow

Userspace BTF loading enters through `btf_new_fd()`, which calls `btf_parse()`, allocates a BTF ID, and exposes an anonymous inode fd. `btf_parse()` copies the user blob, parses the header, string section, optional layout section, and type section, checks type tags, builds struct metadata for BPF special fields, fixes graph/kptr ownership metadata, finalizes verifier logs, initializes refcounting, and returns a live `struct btf`.

The type-section verifier is two-pass. `btf_check_all_metas()` walks raw type records, dispatches to each kind's `check_meta()` callback, validates string offsets and extra payload lengths, and appends type pointers to `btf->types`. `btf_check_all_types()` then allocates resolved state and resolves all types needing graph validation. `btf_resolve()` performs bounded DFS through modifier, pointer, array, struct, var, func, decl-tag, and datasec references, detecting loops and enforcing sink rules by resolve mode. Member layout validation happens when struct/array resolution reaches concrete member types.

Kernel BTF follows related but distinct paths. `btf_parse_vmlinux()` parses the built-in `__start_BTF` to `__stop_BTF` range with kernel logging, captures the `bpf_ctx_convert` type, sorts/names indexes, and allocates an ID. With module BTF enabled, `btf_module_notify()` parses module BTF at module load, optionally parses a distilled base BTF and relocates it against vmlinux through `btf_relocate()`, publishes sysfs BTF data, tracks live module state, and purges CO-RE caches on module load/unload.

Verifier integration uses BTF as typed policy. `btf_validate_prog_ctx_type()` and `btf_is_prog_ctx_type()` validate program context pointer types. `btf_prepare_func_args()` converts function BTF into subprogram argument expectations, honoring `arg:` decl tags for context, trusted/untrusted pointer, nonnull/nullable, and arena handling. `btf_ctx_access()` and `btf_struct_access()` walk BTF struct layouts, classify accesses as scalar, pointer, struct, untrusted memory, or rejected special-field access.

CO-RE relocation uses `bpf_core_apply()`: find target candidates by essential type name in vmlinux first and modules second, cache candidates under `cand_cache_mutex`, call libbpf CO-RE calculation helpers, then patch the instruction. kfunc registration validates BTF function prototypes and iterator naming/shape, stores per-hook ID/flag sets, applies split-BTF relocation maps, and later checks program-hook allowance and filters during verifier calls.

## Dependencies

The file depends heavily on Linux kernel BPF, verifier, module, sysfs, IDR, RCU, sorting, string, uaccess, and memory allocation facilities. Its BTF wire structures and constants come from UAPI headers such as `uapi/linux/btf.h` and `uapi/linux/bpf.h`; many inline type predicates and BPF field records come from kernel BTF/BPF headers.

It includes `../tools/lib/bpf/relo_core.h` for CO-RE compatibility, candidate specification, relocation calculation, and instruction patching helpers. Module BTF relocation is delegated to `btf_relocate()`, declared outside this file and backed by the wrapper source `btf_relocate.c` in this subset. Context-conversion structures are generated from `linux/bpf_types.h`. Optional behavior is gated by configuration symbols including `CONFIG_DEBUG_INFO_BTF`, `CONFIG_DEBUG_INFO_BTF_MODULES`, `CONFIG_MODULE_ALLOW_BTF_MISMATCH`, `CONFIG_SYSFS`, `CONFIG_PROC_FS`, `CONFIG_BPF_JIT`, and `CONFIG_CFI`.

Runtime dependencies include `bpf_get_btf_vmlinux()`, verifier logging helpers, kfunc ID set utilities, kallsyms lookup for destructors, module reference APIs, anon inode fd creation, and BPF struct-ops descriptor helpers.

## Integration Points

- BPF syscall path: `BPF_BTF_LOAD` style loading reaches `btf_new_fd()`, while object info and ID lookup use `btf_get_info_by_fd()` and `btf_get_fd_by_id()`.
- BPF verifier: program context validation, function argument preparation, struct field access, typed pointer matching, kfunc checks, and extension function signature matching all call into this file.
- vmlinux and module debug info: built-in BTF is parsed during BPF initialization; module notifier callbacks publish and retire module BTF objects and sysfs binary attributes.
- libbpf CO-RE logic: kernel-side CO-RE relocation calls the shared relocation helpers after building kernel/module candidate lists.
- Map value metadata: special BPF fields parsed from user BTF inform map operations, lifetime checks, graph ownership checks, and direct-access rejection.
- kfunc and destructor registration: initcall/module-init registration APIs attach typed function ID sets and destructor mappings to the owning BTF object.
- struct_ops: `__register_bpf_struct_ops()` associates BPF struct-ops descriptors with the owner module or vmlinux BTF.

## Risks

- Type graph resolution is security-sensitive: missed loop detection, bad sink rules, or incorrect resolved ID/size caching could admit malformed BTF or reject valid split/module BTF.
- Many size and offset calculations cross bit/byte boundaries; integer overflow, U32 truncation, array flattening, flexible array handling, and bitfield interpretation are recurring hazards.
- Split BTF and distilled-base relocation require IDs from `.BTF_ids`, kfunc sets, and destructor tables to be remapped consistently. Stale or missing `base_id_map` handling can make registrations point at wrong kernel types.
- Lifetime and concurrency are delicate. BTF objects are exposed by fd, IDR, module lists, sysfs, verifier caches, kfunc tables, and CO-RE candidate caches, requiring correct refcounts, module references, RCU freeing, and cache purging.
- Special field parsing embeds BPF ownership policy. Mistakes around graph root/node cycles, kptr destructor discovery, uptr page limits, or direct access checks can become verifier soundness issues.
- The BTF display code reads kernel memory for pretty printing; safe-copy paths and `BTF_SHOW_UNSAFE` flag handling must avoid faulting or leaking unintended data.
- `btf_iter.c` and `btf_relocate.c` in this subset are include wrappers, so build integration depends on relative include paths into `tools/lib/bpf`; changes in layout can break kernel compilation even if this file is unchanged.

## Test and Build Signals

- Compile signals: successful kernel/BPF build across configurations with and without `CONFIG_DEBUG_INFO_BTF_MODULES`, `CONFIG_SYSFS`, `CONFIG_PROC_FS`, `CONFIG_BPF_JIT`, and `CONFIG_CFI`; no unresolved symbols for CO-RE, module BTF relocation, kfunc registration, or struct-ops helpers.
- BTF load tests should exercise malformed headers, string sections, type-section alignment, unsupported header extensions, each BTF kind's metadata validation, deep/cyclic type graphs, split BTF base references, type tags, and layout section parsing.
- Verifier selftests should cover program context BTF, global function BTF argument conversion, `arg:` decl tags, trusted/untrusted pointer rules, kfunc hook filtering, iterator kfunc prototype/naming checks, and extension prototype matching.
- Map-value tests should cover spin locks, timers, workqueues, graph root/node ownership, kptr/ref destructor mapping, percpu kptr, uptr limits, duplicate/overlapping fields, and direct-access rejection.
- Module tests should load/unload modules with valid, missing, mismatched, and distilled-base BTF, and verify BTF ID visibility, sysfs attributes, module references, and CO-RE cache purging.
- CO-RE tests should verify candidate selection by essential names, vmlinux-before-module precedence, ambiguous/no-candidate diagnostics, module unload behavior, and relocation patch correctness.
