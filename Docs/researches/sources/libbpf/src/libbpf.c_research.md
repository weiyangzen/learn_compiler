# Research: sources/libbpf/src/libbpf.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/libbpf/src/libbpf.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/libbpf/src/libbpf.c/chunk-77a048c8f36b-00001-of-00002_research.md` |
| 2 | 262144-405830 | `Docs/researches/chunks/sources/libbpf/src/libbpf.c/chunk-77a048c8f36b-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-77a048c8f36b-00001-of-00002`

## `sources/libbpf/src/libbpf.c`

**Purpose:**  
This chunk is the core of libbpf’s ELF object loader: it opens eBPF ELF objects, parses sections/symbols/BTF/BTF.ext, discovers programs and maps, collects relocations, resolves externs, prepares maps/programs, applies CO-RE and subprogram relocations, loads BTF/maps/programs into the kernel, and supports pinning/unpinning.

**Important Symbols And Configuration:**  
- Public entry points visible here include `bpf_object__open_file`, `bpf_object__open`, `bpf_object__open_mem`, `bpf_object__prepare`, `bpf_object__load`, map/program pin APIs, map reuse/autocreate APIs, version/print APIs.
- Central state structs: `struct bpf_object`, `struct bpf_program`, `struct bpf_map`, `struct elf_state`, `struct reloc_desc`, `struct extern_desc`, `struct module_btf`, `struct bpf_struct_ops`.
- Section constants drive interpretation: `.data`, `.bss`, `.rodata`, `.kconfig`, `.ksyms`, `.struct_ops`, `.struct_ops.link`, `.addr_space.1`.
- Relocation types include map loads, data references, extern loads/calls, subprogram calls/addresses, CO-RE, and instruction-array jump tables.
- Name tables map kernel enum values to strings for attach types, link types, map types, and program types.
- Runtime knobs include `LIBBPF_LOG_LEVEL`, `LIBBPF_BPF_TOKEN_PATH`, `bpf_object_open_opts`, custom BTF path, kconfig string, kernel log buffers, and token path.

**Dependencies:**  
Uses Linux UAPI headers, BPF syscalls/helpers from `bpf.h`, BTF handling from `btf.h`, libelf/GElf for ELF parsing, zlib for `/boot/config-*` and `/proc/config.gz`, procfs files such as `/proc/kallsyms` and `/proc/<pid>/fdinfo`, bpffs at `/sys/fs/bpf`, and internal utilities from `libbpf_internal.h`, `hashmap.h`, `bpf_gen_internal.h`, and `zip.h`.

**Integration Role:**  
The load path is staged: `bpf_object_open()` initializes ELF, collects sections/programs/BTF/externs/maps/relocations, then `bpf_object_prepare()` resolves token/BTF/externs, sanitizes maps, initializes struct_ops, relocates code/data/CO-RE, loads BTF, creates maps, and sanitizes programs. `bpf_object_load()` then loads entry programs, initializes prog arrays, prepares struct_ops map values, and cleans temporary BTF/module state.

**Notable Mechanics:**  
- Map FDs are preallocated with placeholder memfds so relocations can reference stable FD numbers before actual kernel map creation.
- BTF is patched for DATASEC sizes/offsets and sanitized for older kernels lacking newer BTF features.
- CO-RE relocation searches vmlinux BTF first, then module BTFs unless a custom BTF override is used.
- Subprogram code is appended per main program, so call offsets are recalculated independently for each entry program.
- Externs support `.kconfig` values, kallsyms-based ksyms, typed ksyms/kfuncs via BTF, weak unresolved defaults, and virtual `LINUX_*` values.
- Internal global data maps can be mmap-backed and later remapped onto kernel map memory.
- Verifier logs are post-processed to replace poisoned relocation errors with clearer map, kfunc, or CO-RE diagnostics.

**Risks And Edge Cases:**  
- Many paths depend on kernel feature probing; behavior changes across kernel versions.
- FD placeholder reuse is delicate: breaking `reuse_fd()` assumptions would corrupt relocation/load behavior.
- BTF mutation can invalidate type/string pointers, and some functions explicitly refetch after edits.
- CO-RE and struct_ops depend heavily on BTF consistency; missing or incompatible types return hard errors.
- Pinning requires bpffs and sanitizes generated path names differently for object-level pinning.
- Kconfig parsing accepts compressed or plain config files but treats unresolved strong externs as fatal.
- Cross-endian objects are converted for introspection but rejected for actual kernel loading unless generating a loader.
- The chunk ends mid-file at `bpf_map__destroy`, so destruction/close logic is only partially visible.

**Study Notes:**  
Start with `bpf_object_open()`, `bpf_object_prepare()`, and `bpf_object_load()` to understand the lifecycle. Then trace maps through `bpf_object__init_maps()` and `bpf_object__create_maps()`, programs through `bpf_object__add_programs()` and `bpf_object__load_progs()`, and relocations through `bpf_object__collect_relos()` plus `bpf_object__relocate()`. For ABI/tooling relevance, focus on ELF section handling, BTF/BTF.ext parsing, relocation descriptors, placeholder FD reuse, and kernel feature-dependent fallbacks.

### Chunk 2: `chunk-77a048c8f36b-00002-of-00002`

## `sources/libbpf/src/libbpf.c`

Partial chunk covering major libbpf runtime APIs for object/program/map lifecycle, section classification, attach helpers, perf buffers, CPU mask parsing, and skeleton wiring.

**Purpose:** This portion implements public and internal libbpf operations after object parsing: closing/freeing `bpf_object`, mutating and querying `bpf_program`/`bpf_map`, resolving SEC() definitions to BPF program/attach types, attaching loaded programs to kernel/user hooks, managing `bpf_link`, reading perf buffers, and populating bpftool-generated skeleton structs.

**Important symbols/configuration:**
- Lifecycle: `bpf_object__close`, `bpf_map__destroy`, `bpf_program__set_*`, `bpf_map__set_*`, `bpf_link__destroy`, `bpf_link__disconnect`.
- Program metadata/accessors: `bpf_program__name`, `bpf_program__section_name`, `bpf_program__insns`, `bpf_program__fd`, `bpf_program__type`, `bpf_program__expected_attach_type`.
- Program cloning/loading: `bpf_program__clone` builds `bpf_prog_load_opts`, merges caller opts with program/object defaults, conditionally passes BTF func/line info, and intentionally avoids binding rodata maps.
- Section registry: `section_defs[]`, `SEC_DEF`, `libbpf_register_prog_handler`, `libbpf_unregister_prog_handler`, `find_sec_def`, `libbpf_prog_type_by_name`, `libbpf_attach_type_by_name`.
- Attach helpers: kprobe/uprobe/syscall/USDT/tracepoint/raw tracepoint/BTF-ID/cgroup/tcx/netkit/freplace/iter/netfilter/struct_ops helpers.
- Map APIs: `bpf_map__fd`, `bpf_map__name`, `bpf_map__set_value_size`, `bpf_map__set_initial_value`, map iteration/find helpers, typed lookup/update/delete wrappers with size validation.
- BTF helpers: `btf_get_kernel_prefix_kind`, `find_attach_btf_id`, `find_kernel_btf_id`, `libbpf_find_vmlinux_btf_id`, `bpf_program__set_attach_target`.
- Perf buffer: `perf_buffer__new`, `perf_buffer__new_raw`, `perf_buffer__poll`, `perf_buffer__consume`, `perf_event_read_simple`.
- Skeleton: `bpf_object__open_skeleton`, `bpf_object__load_skeleton`, `bpf_object__attach_skeleton`, `bpf_object__detach_skeleton`, `bpf_object__destroy_skeleton`, subskeleton support.

**Dependencies:** Heavy Linux ABI usage: BPF syscalls/wrappers (`bpf_prog_load`, `bpf_link_create`, `bpf_map_update_elem`, etc.), `perf_event_open`, `ioctl(PERF_EVENT_IOC_*)`, `epoll`, `mmap`, tracefs/debugfs files, `/sys/devices/system/cpu/*`, ELF/libelf, BTF APIs, zip archive helpers for APK/archive uprobe resolution, and libbpf internal utilities/macros such as `OPTS_GET`, `OPTS_VALID`, `libbpf_err`, `ERR_PTR`, `kernel_supports`, `zfree`, `str_has_pfx`.

**Integration role:** This is a central integration layer between parsed BPF ELF objects and live kernel resources. `section_defs[]` maps ELF `SEC()` names into program types, attach types, flags, and auto-attach handlers. Attach helpers convert user-facing libbpf APIs and skeleton auto-attach into kernel `bpf_link_create`, perf-event, tracefs, or legacy probe operations. Skeleton functions bridge generated C skeleton metadata to resolved `bpf_object`, `bpf_map`, `bpf_program`, mmaped data, and links.

**Risks and edge cases:**
- Many setters reject changes after object load or map creation (`-EBUSY`, `-EINVAL`); caller ordering is critical.
- Custom section handlers are global mutable state and use monotonically increasing handler IDs; unregister compacts the array.
- Probe attachment has multiple kernel-dependent modes: modern perf probe, BPF links, and legacy tracefs event creation. Cleanup paths are important to avoid stale tracefs events.
- `sscanf("%m...")` allocations require careful frees; this chunk generally frees parsed strings on all paths.
- `parse_cpu_mask_str` uses byte-sized `bool` allocation via `realloc(*mask, end + 1)`, relying on `sizeof(bool) == 1`.
- `perf_event_read_simple` handles ring-buffer wraparound with a scratch copy buffer; malformed event sizes or callback errors stop processing.
- `bpf_map__initial_value` writes `*psize` without checking for NULL in the non-struct_ops path.
- `bpf_object__open_skeleton` returns after populate failures without closing the newly opened object in this visible code path.
- BTF/module resolution depends on available vmlinux/module BTF and correct attach-name prefixes.

**Study notes:** Read this chunk as libbpf’s user-facing “runtime control plane”: APIs validate object state, translate high-level names/options into kernel ABI fields, then create FDs/links and manage ownership. The section-definition table is the key dispatch point for understanding automatic program type inference and skeleton auto-attach behavior. The attach implementations are also good examples of compatibility layering: prefer modern BPF links when available, fall back to perf-event ioctls or tracefs legacy probes where required.
