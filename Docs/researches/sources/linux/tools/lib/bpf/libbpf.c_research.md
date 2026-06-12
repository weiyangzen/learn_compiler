# Research: sources/linux/tools/lib/bpf/libbpf.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c3f81984e68a_0001: lines 1-9444
- chunk_954999b8ba46_0002: lines 9445-14771

## Synthesized Findings

### chunk_c3f81984e68a_0001 lines 1-9444

# Chunk Research: chunk_c3f81984e68a_0001

Source: `sources/linux/tools/lib/bpf/libbpf.c`
Line range: 1-9444

## Scope

This chunk covers the front half of libbpf's central ELF object loader. It defines the core in-memory model for `struct bpf_object`, `struct bpf_program`, `struct bpf_map`, extern descriptors, ELF section tracking, struct_ops state, and relocation descriptors. It also implements object opening from file or memory, ELF/BTF/BTF.ext collection, BTF-defined map parsing, global data and kconfig map initialization, extern discovery and resolution, CO-RE and non-CO-RE relocation, map creation/reuse/pinning, program load, verifier-log fixups, object prepare/load orchestration, and object/program/map pin APIs up to `bpf_object__unpin()`.

The chunk ends at line 9444 in the middle of `bpf_object__unpin()`. Cleanup, public accessors, SEC-definition tables, attach helpers, iterator APIs, map value APIs, link handling, and many section-definition callbacks continue in later chunks.

## APIs And Entry Points

- Logging/version APIs: `libbpf_set_print()`, `libbpf_print()`, `libbpf_set_strict_mode()`, `libbpf_major_version()`, `libbpf_minor_version()`, `libbpf_version_string()`. Printing is routed through an atomic global `__libbpf_pr`, with default stderr filtering controlled by `LIBBPF_LOG_LEVEL`.
- BTF helpers exported or shared inside libbpf: `skip_mods_and_typedefs()`, `btf_kind_str()`, `parse_btf_map_def()`, `bpf_core_essential_name_len()`, `bpf_core_free_cands()`, `bpf_core_add_cands()`, `bpf_core_types_are_compat()`, `bpf_core_types_match()`, `bpf_object__sanitize_btf()`.
- Object open/load APIs: `bpf_object__open_file()`, `bpf_object__open()`, `bpf_object__open_mem()`, `bpf_object__prepare()`, `bpf_object__load()`. The internal `bpf_object_open()` performs the full open-time pipeline and `bpf_object_load()` performs prepare plus program load.
- Map APIs in this chunk: `bpf_map__autocreate()`, `bpf_map__set_autocreate()`, `bpf_map__set_autoattach()`, `bpf_map__autoattach()`, `bpf_map__reuse_fd()`, `bpf_map__max_entries()`, `bpf_map__inner_map()`, `bpf_map__set_max_entries()`, `bpf_map__pin()`, `bpf_map__unpin()`, `bpf_map__set_pin_path()`, `bpf_map__pin_path()`, alias `bpf_map__get_pin_path()`, `bpf_map__is_pinned()`.
- Program/object pin APIs: `bpf_program__pin()`, `bpf_program__unpin()`, `bpf_object__pin_maps()`, `bpf_object__unpin_maps()`, `bpf_object__pin_programs()`, `bpf_object__unpin_programs()`, `bpf_object__pin()`, and the start of `bpf_object__unpin()`.
- Search/test-facing APIs: `bpf_object__find_program_by_name()` and `bpf_object_set_feat_cache()`.
- Internal syscall-heavy APIs: `bpf_object__create_maps()`, `bpf_object__load_progs()`, `bpf_object_load_prog()`, `bpf_object_prepare_token()`, `bpf_object__probe_loading()`, `bpf_object__sanitize_and_load_btf()`.

## Data Model And State

- `struct bpf_object` is the aggregate loader state. It owns object identity, license, kernel version, object state (`OBJ_OPEN`, `OBJ_PREPARED`, `OBJ_LOADED`), program/map arrays, extern descriptors, ELF parse state, BTF/BTF.ext/vmlinux/module BTFs, generated-loader state, optional kernel log buffer, fd arrays for module BTF references, token state, arena and jump-table data, and BPF FS token path.
- `struct bpf_program` tracks one ELF function/program: name, section, original section instruction range, mutable instruction image, relocation descriptors, verifier-log settings, load flags, inferred program type/attach type, attach BTF state, func/line info, hash, subprogram append offsets, autoload/autoattach, and exception callback index.
- `struct bpf_map` tracks user-defined maps, libbpf internal maps, map-in-map inner maps, struct_ops maps, arena maps, pin state, reuse state, mmap initialization image, BTF type IDs, initial map/prog slots, and exclusive-program hash state.
- `struct extern_desc` represents `.kconfig` and `.ksyms` externs. It stores ELF symbol index, local BTF IDs, weak/strong status, kconfig type/offset metadata, or ksym address/BTF/module-fd metadata.
- `struct elf_state` retains libelf handles, section descriptors, symbol/string table indices, special section indices, and raw data pointers used during open-time collection. `bpf_object__elf_finish()` deliberately invalidates these after open-time processing.
- Relocations are normalized into `struct reloc_desc` with `RELO_LD64`, `RELO_CALL`, `RELO_DATA`, `RELO_EXTERN_LD64`, `RELO_EXTERN_CALL`, `RELO_SUBPROG_ADDR`, `RELO_CORE`, and `RELO_INSN_ARRAY`.

State transitions are strict: open creates `OBJ_OPEN`; prepare may create kernel BTF/maps and leaves `OBJ_PREPARED`; load creates programs, initializes prog arrays and struct_ops values, then sets `OBJ_LOADED` even on failure after cleanup. Map mutators reject changes after creation/reuse through `map_is_created()`.

## Open-Time Control Flow

`bpf_object_open()` validates options, chooses file or memory input, creates `struct bpf_object`, stores logging/token/custom-BTF/kconfig options, then runs:

1. `bpf_object__elf_init()` validates a 64-bit relocatable BPF ELF, sets byte order, gets section string table, and opens either memory-backed or fd-backed ELF.
2. `bpf_object__elf_collect()` finds the symbol table, classifies sections, initializes license/version, collects program functions from executable sections, records `.maps`, `.BTF`, `.BTF.ext`, `.data*`, `.rodata*`, `.bss*`, struct_ops, arena, jump-table, and relocation sections. Programs are sorted by section and instruction offset.
3. `bpf_object__init_btf()` loads `.BTF` and `.BTF.ext`, sets pointer size to 8, and maps BTF.ext records back to ELF section indices.
4. `bpf_object__collect_externs()` scans undefined global/weak symbols, validates matching BTF extern VAR/FUNC entries under `.kconfig` or `.ksyms`, computes kconfig layout, rewrites ksym extern BTF into allocated variables/functions acceptable to the kernel, and adds dummy ksym variable metadata when needed.
5. `bpf_object_fixup_btf()` fixes DATASEC sizes and variable offsets from ELF symbols and handles hidden/internal visibility by marking VARs static.
6. `bpf_object__init_maps()` parses BTF-defined maps, creates internal `.data`, `.rodata`, `.bss`, `.kconfig`, and struct_ops maps.
7. `bpf_object_init_progs()` resolves each program section through `find_sec_def()` and optional section setup callbacks.
8. `bpf_object__collect_relos()` dispatches relocation sections to program, map, or struct_ops collectors and sorts relocation descriptors.

On success, ELF resources are released while copied instructions, BTF, maps, externs, and relocation descriptors remain in `bpf_object`.

## Map Handling

BTF map definitions are parsed by `parse_btf_map_def()`. It recognizes `type`, `max_entries`, `map_flags`, `numa_node`, `key_size`, `key`, `value_size`, `value`, `values`, `pinning`, and `map_extra`. The `values` member handles map-in-map and prog-array initialization slots and must be last. Ring buffers have `max_entries` rounded up to a page-size power-of-two multiple.

Internal maps are synthesized for global data. Names are generated by `internal_map_name()` with historical object-prefix behavior for `.data`, `.bss`, and `.rodata`, and direct truncation for custom dot sections. Internal arrays get anonymous mmap-backed initialization images; mmapable maps are identified by DATASEC VAR linkage.

Map creation uses placeholder fds from `create_placeholder_fd()` so relocation can patch stable fd numbers before real kernel maps exist. `bpf_object__create_map()` creates inner maps, attaches BTF IDs when supported, strips BTF from unsupported map types, handles struct_ops vmlinux value type IDs/module BTF fds, supports generated-loader emission, retries without BTF on failure, and swaps the placeholder fd to the real map fd with `reuse_fd()`.

`bpf_object__create_maps()` handles auto-create, pinned-map reuse, auto-pinning, internal map population/freeze/remap, arena mmap setup, and map-in-map initial slots. Prog-array initial slots are deferred until after programs load.

## Program And Relocation Flow

Program collection splits ELF executable sections by `STT_FUNC` symbols. Static programs outside `.text` are rejected. Section names starting with `?` make programs default to `autoload = false`.

Program relocations are collected by `bpf_object__collect_prog_relos()`, which maps ELF relocation offsets to owning `bpf_program` via sorted program ranges. `bpf_program__record_reloc()` classifies relocations into extern calls/loads, subprogram calls, subprogram addresses, generic maps, global data maps, arena data, and instruction-array jump tables.

CO-RE relocation is handled first in `bpf_object__relocate_core()`: optional custom BTF is parsed, candidate lists are cached by local type ID, target candidates are found in vmlinux first and module BTFs only if needed, relocations are recorded, and non-generated loading patches instructions immediately with `bpf_core_patch_insn()`.

Subprogram call relocation is recursive per entry program. `bpf_object__relocate_calls()` resets subprogram offsets for each main program, `bpf_object__reloc_code()` appends needed `.text` subprograms to the main program image, copies their relocation descriptors, relocates nested calls, updates func/line BTF.ext offsets, and rewrites call immediates. `RELO_SUBPROG_ADDR` marks `BPF_PSEUDO_FUNC` loads and is verified rather than patched in data relocation.

Data relocation (`bpf_object__relocate_data()`) patches map fd loads, map-value address loads, kconfig extern map offsets, ksym addresses or typed BTF IDs, kfunc call IDs and module BTF fd indices, and jump-table instruction-array maps. If a referenced map was intentionally not created, loads are poisoned with identifiable invalid helper calls so verifier log fixups can explain the missing map.

Generated-loader mode does not issue normal syscalls for maps/progs/BTF. Instead this chunk records BTF, map, program, extern, and CO-RE operations into `obj->gen_loader`, assumes feature support, and keeps placeholder fds only as internal validity tokens.

## BTF, Externs, And Kernel Feature Handling

BTF is required if BTF maps, struct_ops, or externs require it. `bpf_object__sanitize_btf()` rewrites unsupported BTF kinds or metadata based on feature probes: VAR/DATASEC, FUNC/FUNC_PROTO/global funcs, FLOAT, DECL_TAG, TYPE_TAG, ENUM64, question-mark DATASEC names, and newer BTF layout information. Sanitization clones BTF so the original remains usable by libbpf.

`bpf_object__load_vmlinux_btf()` loads vmlinux BTF only when needed by CO-RE, typed ksyms, struct_ops, LSM, or tracing programs. Module BTFs are lazily loaded by iterating kernel BTF IDs, skipping vmlinux, and storing fd/name/BTF objects for later candidate or ksym lookup.

Kconfig extern resolution supports real `CONFIG_*` values from supplied memory, `/boot/config-$(uname -r)`, or `/proc/config.gz`, plus virtual `LINUX_KERNEL_VERSION`, `LINUX_HAS_BPF_COOKIE`, and `LINUX_HAS_SYSCALL_WRAPPER`. Strong unresolved externs fail load; weak unresolved externs default to zero.

Ksym resolution has two paths: typeless variable ksyms use `/proc/kallsyms`; typed variables and functions use vmlinux/module BTF matching and compatibility checks. Module kfuncs populate `obj->fd_array` and `ext->ksym.btf_fd_idx` for verifier-visible module BTF references.

## Prepare And Load Flow

`bpf_object_prepare()` is the major preparation pipeline:

1. Prepare optional or mandatory BPF token.
2. Probe trivial program loading and bump memlock.
3. Load vmlinux BTF if needed.
4. Resolve externs.
5. Sanitize internal map mmap flags for kernel support.
6. Initialize kernel struct_ops maps and adjust referenced struct_ops program autoload.
7. Relocate CO-RE, calls, data, jump tables, exception callbacks, and BTF.ext info.
8. Sanitize and load object BTF.
9. Create/reuse/populate/pin maps.
10. Sanitize helper calls in programs for older kernels.

`bpf_object_load()` checks one-shot state and native endianness, prepares if necessary, loads non-subprogram autoloaded programs through `bpf_object__load_progs()`, initializes prog-array slots, writes loaded program fds into struct_ops kernel value data, finalizes generated-loader output when applicable, frees transient BTF/module fd arrays, and cleans up pins/fds on failure.

`bpf_object_load_prog()` builds `bpf_prog_load_opts`, validates type-specific requirements, injects BTF func/line info, token fd, fd array, section-specific prepare-load callback effects, and handles verifier logging. It retries once with logging if initial load fails, expands owned log buffers on `ENOSPC`, post-processes verifier logs for poisoned CO-RE/map/kfunc failures, and binds rodata maps to loaded programs when the kernel supports map binding.

## Pinning

Pinning helpers create parent directories, verify target directories live on bpffs via `statfs()` and `BPF_FS_MAGIC`, and call `bpf_obj_pin()`/`unlink()`. Object-level map pinning skips non-autocreated maps, can derive sanitized names from a root path, and rolls back already pinned maps on failure. Object-level program pinning requires `OBJ_LOADED` and similarly rolls back already pinned programs. `bpf_object__pin()` pins maps first, then programs, and unpins maps if program pinning fails.

## Dependencies

- System and kernel APIs: libelf/gelf, zlib, `mmap`, `statfs`, `rlimit`, `fcntl`, `/proc/kallsyms`, `/proc/<pid>/fdinfo`, `/boot/config-*`, `/proc/config.gz`, BPF syscalls through wrappers such as `bpf_map_create`, `bpf_prog_load`, `bpf_btf_get_next_id`, `bpf_btf_get_fd_by_id`, `bpf_token_create`, `bpf_obj_get`, `bpf_obj_pin`, `bpf_map_update_elem`, `bpf_map_freeze`, and `bpf_prog_bind_map`.
- Internal libbpf headers and helpers: `libbpf.h`, `bpf.h`, `btf.h`, `libbpf_internal.h`, `hashmap.h`, `bpf_gen_internal.h`, `zip.h`; functions/macros such as `OPTS_GET`, `OPTS_VALID`, `libbpf_ensure_mem`, `libbpf_reallocarray`, `reuse_fd`, `ensure_good_fd`, `sys_memfd_create`, `bump_rlimit_memlock`, `feat_supported`, `btf_ext` iteration macros, CO-RE calculation/patch helpers, BTF constructors/parsers, and SHA-256 hashing.
- Later-chunk dependencies visible here: `find_sec_def()`, `bpf_map__is_internal()`, `bpf_object__find_map_by_name()`, `bpf_program__fd()`, `bpf_object__prev_map()`, `bpf_object__prev_program()`, `bpf_object__close()`, section definition callback functions, and `libbpf_find_attach_btf_id()` are referenced but defined after this chunk or in other files.

## Risks And Edge Cases

- Placeholder fd reuse is central and fragile: relocations patch placeholder fd values before real map creation; failures in `reuse_fd()` or premature fd closure can invalidate already-relocated instructions.
- Several pointer arithmetic paths use void-pointer GNU extensions and rely on BPF pointer size being exactly 8 while host pointer size may differ for `.maps` relocation slot arrays.
- BTF manipulation invalidates type/string pointers after additions; cloning/fixup code explicitly refetches pointers, but this remains error-prone.
- Weak subprograms and linker-eliminated functions are intentionally skipped in relocation and CO-RE paths. Incorrect range mapping would silently drop or misattribute relocations.
- Generated-loader mode assumes latest kernel support and uses placeholder fds as fake validity markers; code paths must not accidentally issue real syscalls with those placeholders.
- Error cleanup is distributed: open-time failure calls `bpf_object__close()` from a later chunk; prepare/load failure unpins auto-pinned maps, unloads maps/programs, and may set state to `OBJ_LOADED` even after failure to prevent retry.
- Verifier log fixups depend on exact kernel log text patterns and poison constants; kernel message changes can reduce diagnostic quality without changing actual load behavior.
- Kconfig and kallsyms parsing depends on host files and permissions. Missing config/kallsyms or ambiguous symbol resolution fails strong externs and may silently zero weak externs.
- Struct_ops setup depends on kernel/module BTF shape matching local struct fields. Missing nonzero fields, bitfields, type kind mismatches, or invalid program reuse produce hard failures.
- Arena and jump-table support has strict bounds/alignment checks; arena globals require an explicit ARENA map and only one arena map is supported.
- Pinning assumes bpffs and sanitized path names for object-level map pinning. Program pinning does not sanitize program names in this chunk.

## Unresolved Cross-Chunk References

- `bpf_object__unpin()` begins at line 9443 and is incomplete in this chunk; its implementation continues immediately after the range.
- Destruction and final cleanup are referenced but not included here: `bpf_map__destroy()` and `bpf_object__close()` start after line 9444.
- Public map/program accessors and mutators after load are mostly outside this chunk.
- SEC-definition table and `find_sec_def()` are only forward-declared here; actual section matching, attach callbacks, and handler registration are later.
- `libbpf_find_attach_btf_id()` is forward-declared here and implemented later; BTF attach target resolution depends on that later logic.
- Iteration macros/functions used by object-level pin rollback (`bpf_object__prev_map`, `bpf_object__prev_program`) are not defined in this visible range.
- Struct_ops relocation collection is forward-declared and partially referenced; its implementation details may be later in the file or outside the captured snippets.


### chunk_954999b8ba46_0002 lines 9445-14771

# Chunk Research: chunk_954999b8ba46_0002

Source: `sources/linux/tools/lib/bpf/libbpf.c`
Line range: 9445-14771

## Scope

This chunk covers the late public API surface of libbpf's oversized implementation file: BPF object teardown, object/program/map accessors and mutators, section definition registration and lookup, BTF attach-target lookup, map element wrappers, `bpf_link` lifecycle, kprobe/uprobe/USDT/tracepoint/raw tracepoint/tracing/cgroup/netns/sockmap/XDP/tcx/netkit/freplace/iterator/netfilter attach helpers, struct_ops attachment, perf buffer management, CPU mask parsing, and skeleton/subskeleton lifecycle helpers.

## APIs And Entry Points

- Object lifecycle and accessors:
  - `bpf_object__close()` tears down an object and all owned resources, including ELF state, loaded FDs, BTF/BTF.ext, maps, programs, extern metadata, feature cache, token path/FD, arena data, jump table data/maps, USDT manager, and generated-loader state.
  - `bpf_object__name()`, `bpf_object__kversion()`, `bpf_object__token_fd()`, `bpf_object__btf()`, `bpf_object__btf_fd()`, `bpf_object__set_kversion()`, and `bpf_object__gen_loader()` expose object metadata and pre-load configuration.
- Program APIs:
  - Program iteration uses `bpf_object__next_program()` / `bpf_object__prev_program()` over `obj->programs`, skipping subprograms.
  - Accessors/mutators include section/name/autoload/autoattach/insns/fd/type/expected attach type/flags/log settings/func info/line info.
  - `bpf_program__set_insns()` reallocates program instructions before object load.
  - `bpf_program__clone()` loads another copy of a prepared program, combining caller `bpf_prog_load_opts` with stored program/object defaults and optional section `prog_prepare_load_fn`.
  - `bpf_program__set_attach_target()` resolves or defers BTF attach target selection for ext/tracing-like programs.
  - `bpf_program__assoc_struct_ops()` associates an already loaded non-struct_ops program with a struct_ops map through `bpf_prog_assoc_struct_ops()`.
- Section definition APIs:
  - Built-in `section_defs[]` maps `SEC()` prefixes to `enum bpf_prog_type`, `enum bpf_attach_type`, flags such as `SEC_ATTACH_BTF`, `SEC_SLEEPABLE`, `SEC_USDT`, `SEC_XDP_FRAGS`, and optional attach callbacks.
  - `libbpf_register_prog_handler()` / `libbpf_unregister_prog_handler()` manage global custom handlers and one optional fallback handler.
  - `libbpf_prog_type_by_name()` and `libbpf_attach_type_by_name()` expose section-name inference.
  - `libbpf_bpf_attach_type_str()`, `libbpf_bpf_link_type_str()`, `libbpf_bpf_map_type_str()`, and `libbpf_bpf_prog_type_str()` return enum display names from arrays declared outside this chunk.
- Map APIs:
  - Map accessors/mutators expose FD, user-visible name, type, flags, extra, NUMA node, key/value sizes, BTF type IDs, initial value, internal status, ifindex, inner-map FD, and exclusive program.
  - Map iteration/search uses `bpf_object__next_map()`, `bpf_object__prev_map()`, `bpf_object__find_map_by_name()`, and `bpf_object__find_map_fd_by_name()`.
  - Element wrappers `bpf_map__lookup_elem()`, `bpf_map__update_elem()`, `bpf_map__delete_elem()`, `bpf_map__lookup_and_delete_elem()`, and `bpf_map__get_next_key()` validate key/value sizes before forwarding to syscall wrappers.
- Link APIs:
  - `bpf_link__update_program()`, `bpf_link__disconnect()`, `bpf_link__destroy()`, `bpf_link__fd()`, `bpf_link__pin_path()`, `bpf_link__open()`, `bpf_link__detach()`, `bpf_link__pin()`, and `bpf_link__unpin()` manage link handles, pinning, and detachment.
  - Attach APIs include perf event, kprobe, ksyscall, kprobe multi/session, uprobe multi, uprobe, USDT, tracepoint, raw tracepoint, BTF-ID tracing/LSM, cgroup, netns, sockmap, XDP, cgroup opts, tcx, netkit, freplace, iterator, netfilter, and generic `bpf_program__attach()`.
  - Struct ops link APIs include `bpf_map__attach_struct_ops()` and `bpf_link__update_map()`.
- Perf buffer APIs:
  - `perf_buffer__new()`, `perf_buffer__new_raw()`, `perf_buffer__free()`, `perf_buffer__epoll_fd()`, `perf_buffer__poll()`, `perf_buffer__buffer_cnt()`, `perf_buffer__buffer_fd()`, `perf_buffer__buffer()`, `perf_buffer__consume_buffer()`, and `perf_buffer__consume()`.
- CPU and skeleton APIs:
  - `parse_cpu_mask_str()`, `parse_cpu_mask_file()`, and `libbpf_num_possible_cpus()` parse sysfs CPU masks.
  - `bpf_object__open_skeleton()`, `bpf_object__open_subskeleton()`, `bpf_object__destroy_subskeleton()`, `bpf_object__load_skeleton()`, `bpf_object__attach_skeleton()`, `bpf_object__detach_skeleton()`, and `bpf_object__destroy_skeleton()` implement generated skeleton lifecycle.

## Control Flow

- Object teardown starts at `bpf_object__close()`. It returns immediately for `NULL`/ERR pointers, performs post-load cleanup for prepared-but-not-loaded objects, frees auxiliary managers/loaders/ELF state, unloads kernel resources, frees BTF data, destroys each map with `bpf_map__destroy()`, exits each program through `bpf_program__exit()`, closes token/jump-table FDs, then frees `obj`.
- Program and map setters are mostly guarded by load/create state. Program type, instructions, flags, attach type, and log settings reject changes after `OBJ_LOADED`; map type/flags/extra/NUMA/key/value/ifindex reject changes once `map_is_created(map)` is true.
- `bpf_program__clone()` forms a load attribute in phases: validate program/options/state, seed load options from caller or stored defaults, optionally attach token flag, attach BTF func/line metadata only when kernel feature checks allow it, run section-specific prepare callback, re-apply caller overrides for attach fields, then call `bpf_prog_load()`.
- Section lookup checks custom definitions first, then built-ins, then optional fallback. Matching treats definitions ending in `/` as strict prefixes, ending in `+` as exact-or-`/`-extended matches, and others as exact matches.
- Struct ops relocation collection walks ELF relocation entries, finds the owning struct_ops map by section offset, validates the relocated member is a function pointer, resolves the target program by section/instruction index, enforces `BPF_PROG_TYPE_STRUCT_OPS`, records it in `st_ops->progs[]`, and stores the `struct bpf_program *` in the map's shadow data.
- BTF attach resolution handles program BTF for freplace/ext or `attach_prog_fd`, otherwise kernel/module BTF. Module-qualified names split at `module:function`; generated loader mode records the target and uses placeholder ID `1`.
- Probe attach flow splits into single perf-event probes and multi-link probes:
  - Single kprobes/uprobes use modern PMU files under `/sys/bus/event_source/devices/{kprobe,uprobe}` when available, otherwise create/remove legacy tracefs events under kprobe/uprobe event files.
  - Attach mode options can force legacy, force ioctl perf attach, or require real BPF links.
  - Modern multi kprobe/uprobe/session attach paths validate mutually exclusive inputs, resolve patterns or symbol offsets, fill `bpf_link_create_opts`, allocate a plain `bpf_link`, and call `bpf_link_create()`.
- Tracepoint attach opens a perf event using tracefs event ID, then delegates to perf-event attach. Raw tracepoint opens through `bpf_raw_tracepoint_open_opts()`. BTF-ID tracing/LSM uses `bpf_link_create()` with expected attach type.
- Generic FD-target attachment funnels cgroup/netns/sockmap/XDP/tcx/netkit through `bpf_program_attach_fd()`, which validates a loaded program, allocates `bpf_link`, calls `bpf_link_create()`, and stores the returned link FD.
- `bpf_program__attach()` requires a section attach callback and loaded program, then treats a callback returning success but `NULL` link as unsupported for explicit attach. Skeleton attach differs: it silently skips callback-success/`NULL` links for partially specified auto-attach sections.
- Perf buffer construction validates power-of-two page count, best-effort validates map type, creates epoll, decides CPU count from explicit opts or `libbpf_num_possible_cpus()`, skips offline CPUs for default mode, opens one perf event per CPU, mmaps ring pages, updates the perf-event-array map, and registers each FD with epoll.
- Perf buffer polling waits on epoll and processes records with `perf_event_read_simple()`, which copies wrapped records into scratch memory and advances `data_tail`. Raw event callbacks override sample/lost callback parsing.
- Skeleton opening loads object bytes with `bpf_object_open()`, then populates generated map/program pointers by name. Loading invokes `bpf_object__load()` and fills mmap pointers. Attaching walks autoload/autoattach programs and attachable struct_ops maps. Detach destroys all stored links; destroy detaches, closes the object, and frees skeleton arrays.

## State And Data

- Global custom-section handler state:
  - `custom_sec_defs`, `custom_sec_def_cnt`, `custom_fallback_def`, `has_custom_fallback_def`, and `last_custom_sec_def_handler_id` are process-global and updated without locking in this chunk.
- `struct bpf_object` state touched here includes `state`, `name`, `kern_version`, `token_fd`, `token_path`, `btf`, `btf_vmlinux`, `btf_ext`, `btf_modules`, `gen_loader`, `maps`, `programs`, extern arrays, USDT manager, arena memory, jump table memory/maps, feature cache, and FD arrays.
- `struct bpf_program` state includes `obj`, `name`, `sec_name`, `autoload`, `autoattach`, `insns`, `insns_cnt`, FD, type, expected attach type, flags, ifindex, log buffer/size/level, func/line info, BTF attach IDs/FDS, attach program FD, and `sec_def`.
- `struct bpf_map` state includes user/kernel names, FD, `def`, libbpf map kind, mmap pointer, inner-map metadata, initial slots, struct_ops data/prog arrays, BTF type IDs, ifindex, exclusive program, autocreate/autoattach, and pin path.
- `struct bpf_link` is an ownership wrapper around a kernel link/perf FD plus callbacks. Some links are embedded in `struct bpf_link_perf` or `struct bpf_link_struct_ops` to track extra FDs, legacy probe names, and struct_ops map FD.
- Perf buffer state is split between `struct perf_buffer`, per-CPU `struct perf_cpu_buf`, and epoll event arrays. The perf-event-array map is mutated to point keys at CPU perf FDs and later deleted during free.
- CPU count is cached in a static `cpus` inside `libbpf_num_possible_cpus()` with `READ_ONCE()`/`WRITE_ONCE()`.
- Skeleton structs are caller/generated layouts with size fields (`map_skel_sz`, `prog_skel_sz`, `var_skel_sz`) used for backward-compatible pointer arithmetic.

## Dependencies

- Internal helpers/macros used but defined outside this chunk include `libbpf_err()`, `libbpf_err_ptr()`, `libbpf_ptr()`, `OPTS_VALID`, `OPTS_GET`, `LIBBPF_OPTS`, `DECLARE_LIBBPF_OPTS`, `IS_ERR`, `IS_ERR_OR_NULL`, `PTR_ERR`, `zfree`, `zclose`, `errstr`, `pr_warn`, `pr_debug`, `array_map_mmap_sz`, `bpf_map_mmap_sz`, `bpf_map_mmap_resize`, `map_is_created`, `kernel_supports`, `prog_is_subprog`, `bpf_program__exit`, `bpf_object_post_load_cleanup`, `bpf_object_unload`, `bpf_object__elf_finish`, `bpf_object__load()`, `bpf_object_open()`, `bpf_object__load_vmlinux_btf()`, `load_module_btfs()`, and `libbpf_ensure_mem()`.
- Kernel-facing wrappers/syscalls include `bpf_prog_load`, `bpf_link_create`, `bpf_link_update`, `bpf_link_detach`, `bpf_obj_get`, `bpf_obj_pin`, `bpf_map_*`, `bpf_prog_get_info_by_fd`, `bpf_raw_tracepoint_open_opts`, `bpf_prog_assoc_struct_ops`, `perf_event_open`, `ioctl(PERF_EVENT_IOC_*)`, `mmap`, `munmap`, `epoll_*`, and sysfs/tracefs file I/O.
- BTF/ELF/zip dependencies include `btf__*`, `btf_ext__free`, `btf_load_from_kernel`, `btf_type_by_id`, `btf_is_*`, `btf_vlen`, `btf_array`, `btf__resolve_size`, `btf__add_array`, `elf_*`, `elf_find_func_offset*`, `elf_resolve_*`, and `zip_archive_*`.
- Probe attach behavior depends on host filesystems:
  - `/sys/bus/event_source/devices/kprobe/*`
  - `/sys/bus/event_source/devices/uprobe/*`
  - `/sys/kernel/debug/tracing` or `/sys/kernel/tracing`
  - tracefs event ID and available filter function files
  - `/sys/devices/system/cpu/{online,possible}`
- USDT attach depends on `usdt_manager_new()`, `usdt_manager_attach_usdt()`, and `usdt_manager_free()` outside this chunk.
- Enum name helpers depend on arrays `attach_type_name`, `link_type_name`, `map_type_name`, and `prog_type_name` declared earlier.

## Risks And Edge Cases

- Custom section handler globals are not synchronized. Concurrent registration/unregistration and section lookup could race in multithreaded applications.
- `libbpf_register_prog_handler()` can leak `sec_def->sec` if allocation succeeds but later state update is interrupted only by future code changes; current code has no later failing path after `strdup()`, but the pattern is fragile.
- Many public accessors assume non-`NULL` inputs (`bpf_object__token_fd()`, `bpf_object__btf_fd()`, most program accessors, most map setters). Caller misuse can dereference `NULL`; only selected APIs validate.
- `bpf_object__close()` closes `obj->token_fd` only when `> 0`; if a token FD can validly be `0`, it would not be closed. This may be intentional because `0` is treated as "not set" elsewhere, but it is a visible convention.
- `bpf_program__set_log_buf()` checks `prog->log_size > UINT_MAX` instead of the incoming `log_size`, which looks suspicious in isolation. Cross-chunk context may explain whether this is a bug or pre-existing ABI behavior.
- `map_btf_datasec_resize()` mutates object BTF by adding a new array type and rewriting datasec/var metadata. If resizing BTF fails after resizing mmap, `bpf_map__set_value_size()` clears BTF IDs, which preserves map use but loses type metadata.
- `parse_cpu_mask_str()` reallocates the mask to `end + 1` bytes and then `memset(tmp + *mask_sz, 0, start - *mask_sz)`. It assumes ranges arrive in ascending/non-overlapping order; a later range with `start < *mask_sz` can underflow the size argument. Sysfs CPU masks are normally sorted, but the public parser accepts arbitrary strings.
- Legacy probe creation mutates tracefs and relies on later cleanup. Failures between event creation and link ownership transfer are handled, but process crashes can leave tracefs probe entries.
- Single kprobe/uprobe attach mode falls back to legacy based on PMU type discovery. Missing sysfs files, tracefs permissions, or nonstandard mount layout directly alter behavior.
- Multi-kprobe pattern attach can use either `available_filter_functions_addrs` or `available_filter_functions` plus kallsyms; mismatches between these files and kernel symbol handling are partly compensated for `.llvm.` suffixes but remain environment-sensitive.
- `bpf_map__attach_struct_ops()` returns `libbpf_err_ptr(fd)` when `bpf_link_create()` fails, but `fd` is the raw negative return from wrapper/syscall path rather than explicitly `-errno` in this chunk. The expected convention depends on `bpf_link_create()` implementation outside this chunk.
- Perf buffer record reading trusts `ehdr->size` from the mapped ring. Corrupt or malicious producer data could cause abnormal pointer arithmetic; in normal kernel-produced perf rings this is controlled by the kernel.
- Perf buffer APIs expose raw mmap pointer via `perf_buffer__buffer()` with `buf_size = pb->mmap_size`, excluding the metadata page even though the returned base is the start of the full mapping. Consumers need API-specific expectations from headers/docs.
- `bpf_object__open_skeleton()` returns on populate failure without closing the partially opened object. The generated skeleton destroy path can clean it if called, but direct error handling by callers must be correct.
- `bpf_object__open_subskeleton()` sets variable addresses when found but does not explicitly error if a named variable is absent in the datasec; missing variables may leave caller-provided addresses unchanged.
- Skeleton attach handles old `bpf_map_skeleton` layouts through size checks. Incorrect size fields from generated code can lead to skipped map auto-attach or unsafe pointer arithmetic.

## Unresolved Cross-Chunk References

- Object/program/map structure definitions and most field invariants are outside this chunk, including exact meanings of `OBJ_PREPARED`, `OBJ_LOADED`, `LIBBPF_MAP_*`, `SEC_*`, and map creation state.
- The object load pipeline before this range determines when `sec_def` is assigned, when BTF IDs are loaded, when maps/programs are created, and how `libbpf_prepare_prog_load()` populates attach fields.
- `bpf_program__exit()`, `bpf_map__is_struct_ops()`, `bpf_object_unload()`, and map mmap helpers determine whether teardown and resizing are complete and safe.
- Kernel feature detection (`kernel_supports()` and `FEAT_*` flags) is defined outside this chunk and controls perf link, syscall wrapper, BTF func info, and other paths.
- BTF/module loading helpers (`bpf_object__load_vmlinux_btf()`, `load_module_btfs()`, `btf_load_from_kernel()`) are external to this range but central to tracing/freplace attach resolution.
- ELF symbol and archive helpers for uprobe resolution are declared elsewhere; this chunk only shows their use.
- USDT manager internals are not visible here, so cookie handling, multi-probe expansion, and link cleanup details are cross-chunk.
- Name arrays used by `libbpf_bpf_*_type_str()` are external.
- The public headers define option struct layouts and documented semantics for `bpf_*_opts`; this chunk relies on `OPTS_GET()` defaults but does not show ABI declarations.

