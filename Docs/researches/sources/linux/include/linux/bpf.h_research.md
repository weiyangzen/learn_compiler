# Research: sources/linux/include/linux/bpf.h

## Purpose
This is the central internal BPF kernel header. It defines core map and program objects, verifier-facing type contracts, helper prototypes, link and trampoline infrastructure, BTF-backed object metadata, dynptrs, struct_ops, iterators, offload hooks, syscall-facing object lifetime helpers, and disabled-configuration stubs.

## Important APIs and Data Structures
- `struct bpf_map_ops` is the operation table for every map type, including syscall operations, in-program lookup/update/delete, fd-backed map elements, BTF checking, poke tracking, mmap/poll, local storage hooks, callbacks, memory usage, and iterator metadata.
- `struct bpf_map` stores map type, sizes, flags, BTF ids/records, refcounts, ownership constraints, memcg state, freeze state, element counters, and map-specific private fields.
- BTF object metadata is modeled by `enum btf_field_type`, `struct btf_field`, and `struct btf_record`, with helpers for initializing, copying, zeroing, and freeing map values while excluding spin locks, timers, kptrs, graph nodes, workqueues, user pointers, and task work fields as appropriate.
- Verifier type contracts include `enum bpf_type_flag`, `enum bpf_arg_type`, `enum bpf_return_type`, `struct bpf_func_proto`, `enum bpf_access_type`, and `enum bpf_reg_type`.
- Program interfaces include `struct bpf_prog_ops`, `struct bpf_verifier_ops`, `struct bpf_prog_aux`, and `struct bpf_prog`.
- JIT and trampoline support includes `struct bpf_trampoline`, `struct bpf_tramp_image`, `struct bpf_tramp_link`, dispatcher definitions, architecture trampoline hooks, ksym registration, and text-poke APIs.
- Link support includes `struct bpf_link`, `struct bpf_link_ops`, tracing/raw tracepoint/session links, link priming, fd creation, update, and reference management.
- `struct bpf_token` and `struct bpf_mount_opts` describe delegated BPF capability control for bpffs.
- Struct ops are defined through `struct bpf_struct_ops`, descriptors, state, registration macros, module/refcount helpers, and map/link integration APIs.
- Program arrays and run contexts are defined through `struct bpf_prog_array_item`, `struct bpf_prog_array`, `bpf_prog_run_array()`, and `bpf_prog_run_array_uprobe()`.
- Iterator registration uses `struct bpf_iter_reg`, `struct bpf_iter_aux_info`, iterator metadata structs, and attach/run/query helpers.
- Offload APIs cover device-bound programs, offloaded maps, netdev registration, sockmap, reuseport maps, and device-bound kfunc resolution.
- Numerous extern `struct bpf_func_proto` declarations expose helper prototypes for maps, time, cgroups, sockets, ring buffers, dynptrs, storage, printf, loops, user ring buffers, and more.

## Control Flow
BPF object creation flows from syscall attributes into map/program allocation, BTF validation, verifier checks, id/fd publication, and optional JIT/offload. Program execution uses `bpf_prog` plus program arrays or dispatchers, setting per-task BPF run context and using RCU or tasks-trace RCU depending on sleepability. Map value operations use BTF records to avoid blindly copying internal synchronization or lifetime-managed fields. Attach flows create links, trampolines, cgroup/netns hooks, iterator links, or struct_ops registrations, then publish runtime objects behind refcounts and RCU.

## Dependencies
The header pulls in UAPI BPF/filter definitions, BTF, BPF pointer wrappers, memory control, static calls, workqueues, files, refcounts, mutexes, percpu state, kallsyms, slab allocation, RCU trace, and architecture rqspinlock support. Large portions are gated by `CONFIG_BPF_SYSCALL`, `CONFIG_BPF_JIT`, `CONFIG_NET`, `CONFIG_INET`, `CONFIG_CGROUP_BPF`, `CONFIG_BPF_LSM`, `CONFIG_KEYS`, `CONFIG_MEMCG`, and architecture features.

## Integration Points
This file is the integration hub for the BPF syscall, verifier, JITs, bpffs, BTF, networking/XDP, cgroups, LSM, tracing, perf, struct_ops-enabled subsystems, iterators, map implementations, local storage, offload devices, security hooks, memory accounting, key/signature helpers, and kernel symbol reporting for JITed images.

## Risks
The header encodes many cross-subsystem contracts, so small type, flag, or lifetime changes can break verifier soundness, JIT assumptions, or userspace-visible behavior. Object fields are protected by different mechanisms: refcounts, RCU, tasks-trace RCU, mutexes, per-CPU recursion counters, and static keys. Disabled-configuration stubs must match active signatures and return semantics. Map value copying must preserve internal BPF fields without leaking references or corrupting locks. Verifier flags and register/argument type encodings share bit ranges and are guarded by static assertions.

## Test/Build Signals
Build signals require broad matrix coverage: BPF syscall on/off, JIT on/off, networking on/off, cgroup/LSM/key/memcg/offload combinations, and architecture trampoline support. Runtime signals come from BPF selftests covering maps, verifier, helpers, dynptrs, ring buffers, links, trampolines, struct_ops, iterators, cgroups, netns, XDP, sockmap, offload, tokens, bpffs pin/get, and JIT symbol/text-poke behavior.
