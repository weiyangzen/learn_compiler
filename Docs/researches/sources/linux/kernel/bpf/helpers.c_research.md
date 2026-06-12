# Research: sources/linux/kernel/bpf/helpers.c

## Purpose

`helpers.c` is the central implementation and registration point for many generic eBPF helpers and common BTF kfuncs. It covers map helper wrappers, task and credential queries, time and CPU helpers, string conversion and formatting helpers, user memory copy helpers, timers, workqueues, dynptr operations, BPF-owned object/list/rbtree primitives, task/cgroup reference kfuncs, string-search kfuncs, task-work scheduling, and final kfunc registration. It also exposes `bpf_base_func_proto()` so verifier operations can resolve `BPF_FUNC_*` IDs into verifier-visible helper prototypes.

The file is security and verifier sensitive: most callable surfaces are described by `struct bpf_func_proto` or BTF kfunc flags, and the implementation relies on the verifier to enforce pointer kinds, const sizes, callback signatures, acquire/release ownership, and sleepability.

## Important APIs and Data Structures

- Map helper prototypes: `bpf_map_lookup_elem_proto`, `bpf_map_update_elem_proto`, `bpf_map_delete_elem_proto`, `bpf_map_push_elem_proto`, `bpf_map_pop_elem_proto`, `bpf_map_peek_elem_proto`, and `bpf_map_lookup_percpu_elem_proto`.
- Runtime/task helpers: `bpf_get_current_pid_tgid`, `bpf_get_current_uid_gid`, `bpf_get_current_comm`, `bpf_get_current_cgroup_id`, `bpf_get_current_ancestor_cgroup_id`, `bpf_current_task_under_cgroup`, and task/cgroup acquire/release kfuncs.
- Time and CPU helpers: `bpf_ktime_get_ns`, `bpf_ktime_get_boot_ns`, `bpf_ktime_get_coarse_ns`, `bpf_ktime_get_tai_ns`, `bpf_get_smp_processor_id`, `bpf_get_numa_node_id`, `bpf_jiffies64`, `bpf_per_cpu_ptr`, and `bpf_this_cpu_ptr`.
- Synchronization helpers: `bpf_spin_lock`, `bpf_spin_unlock`, `copy_map_value_locked`, plus preempt and local IRQ kfuncs.
- Formatting helpers: `bpf_bprintf_buffers`, `bpf_bprintf_data`, `bpf_try_get_buffers`, `bpf_bprintf_prepare`, `bpf_bprintf_cleanup`, and `bpf_snprintf`.
- Async map-value state: `struct bpf_async_cb`, `struct bpf_hrtimer`, `struct bpf_work`, `struct bpf_async_kern`, `struct bpf_async_cmd`, and the `BPF_ASYNC_TYPE_*` and `BPF_ASYNC_*` enums. These back both `struct bpf_timer` and `struct bpf_wq`.
- Dynptr support: `struct bpf_dynptr_file_impl`, `bpf_dynptr_init`, `bpf_dynptr_set_null`, `bpf_dynptr_read`, `bpf_dynptr_write`, `bpf_dynptr_data`, slice kfuncs, adjust/clone/copy/memset kfuncs, and file dynptr creation/discard.
- BPF object and graph primitives: `bpf_obj_new`, `bpf_obj_drop`, `bpf_percpu_obj_new`, `bpf_percpu_obj_drop`, `bpf_refcount_acquire`, `bpf_list_*`, `bpf_rbtree_*`, `bpf_list_head_free`, and `bpf_rb_root_free`.
- Iteration and string kfuncs: `bpf_iter_bits_*`, `bpf_strcmp`, `bpf_strcasecmp`, `bpf_strncasecmp`, `bpf_strchr`, `bpf_strchrnul`, `bpf_strnchr`, `bpf_strrchr`, `bpf_strlen`, `bpf_strnlen`, `bpf_strspn`, `bpf_strcspn`, `bpf_strstr`, `bpf_strcasestr`, `bpf_strnstr`, and `bpf_strncasestr`.
- Registration tables: `generic_btf_ids`, `common_btf_ids`, `generic_kfunc_set`, `common_kfunc_set`, and `generic_dtor_ids`.

## Control Flow

Simple helpers are thin wrappers over subsystem operations. Map lookup/update/delete assert BPF RCU protection and call `map->ops`; stack/queue helpers call the map operation directly. Time, CPU, PID, UID/GID, cgroup, and namespace helpers read kernel state, often with RCU or validation around namespace/device identifiers.

`bpf_base_func_proto()` is the main verifier dispatch. It first returns universally available helpers, then gates broader helper groups on `CAP_BPF` token capability, and finally gates tracing/performance helpers on `CAP_PERFMON`. Some helpers are also conditional on compile-time options such as cgroups, cgroup classid, and lockdown checks for kernel memory reads.

Formatting flows through `bpf_bprintf_prepare()`. It validates printable format strings, bounds argument counts, handles `%p*`, string, character, and integer formats, copies unsafe strings into per-CPU scratch buffers when needed, and prepares binary arguments for `bstr_printf()`. `bpf_snprintf()` validates argument array length, calls that preparation path, formats, then releases per-CPU buffers.

Timer and workqueue helpers use a shared async core. `__bpf_async_init()` allocates the backing callback object inside a map value, installs it with `cmpxchg`, checks that the map still has a user reference, and initializes hrtimer or work state. Callback setters update the stored BPF program and callback under reference-management loops. Start and cancel operations either execute directly or queue `irq_work` commands when called from hardirq or IRQ-disabled contexts. Freeing drops callback references after RCU Tasks Trace and regular RCU grace periods to avoid callback use-after-free.

Dynptr operations validate null/read-only state, offset/length bounds, and dynptr type. Local/ringbuf dynptrs use direct memory, skb/xdp/meta dynptrs delegate to packet access helpers, and file dynptrs use `freader`. Copy and memset attempt direct slices first, then fall back to chunked 256-byte local buffers.

BPF object/list/rbtree kfuncs rely on verifier-supplied metadata and offsets. Allocation uses BPF memory allocators, initializes special BTF fields, and release paths call `bpf_obj_free_fields()` before RCU freeing. List and rbtree insertion use owner fields to reject already-linked nodes and drop the containing object on invalid insertion attempts.

`kfunc_init()` registers generic kfuncs for specific program types, destructor kfunc mappings for refcounted kernel objects, and common kfuncs under `BPF_PROG_TYPE_UNSPEC`. It runs at `late_initcall`.

## Dependencies

The file depends on core BPF types and verifier interfaces (`linux/bpf.h`, `linux/filter.h`, `linux/bpf_verifier.h`, BTF metadata, BPF memory allocators, map records, and helper prototype types). It also depends on kernel facilities for RCU, task and pid namespaces, cgroups, hrtimers, workqueues, irq_work, task_work, user memory access, KASAN stack handling, keyrings, PKCS7 verification, freader-backed file reads, ringbuf helpers, skb/xdp byte access, and architecture-specific stack walking and spinlocks.

Several functions are weak prototypes supplied by other build units, including probe-read, trace, perf, task-stack, branch-snapshot, and signal helpers. The code also references helper/kfuncs registered in other iterator or subsystem files through BTF ID tables.

## Integration Points

- Verifier helper resolution integrates through `bpf_base_func_proto()`.
- Verifier BTF/kfunc resolution integrates through `register_btf_kfunc_id_set()` and `register_btf_id_dtor_kfuncs()`.
- Map implementations integrate through `map->ops`, map value records, field destructors, and map user-reference release callbacks such as `bpf_timer_cancel_and_free()`, `bpf_wq_cancel_and_free()`, and `bpf_task_work_cancel_and_free()`.
- Tracing/perf programs integrate via weak helper prototypes and BPF token capability checks.
- BTF metadata integrates through implicit kfunc args, acquire/release flags, destructor registration, and trusted pointer annotations.
- Packet paths integrate through skb/xdp dynptr read/write/slice helpers.
- Cgroup and task helpers integrate with cgroup storage, task refcounts, and RCU lifetime rules.

## Risks

- Reference and callback lifetime is the dominant risk. Timer, workqueue, and task-work helpers combine map lifetime, BPF program refs, task refs, irq_work, workqueue/task_work callbacks, hrtimer callbacks, and multiple RCU grace periods.
- Deadlock avoidance is subtle. Timer cancellation rejects self-cancel and cancellation cycles, async operations avoid recursive irq_work scheduling on the same CPU, and list freeing avoids holding BPF spin locks while dropping contained objects.
- Verifier contract drift would be high impact. Many helpers assume the verifier has enforced pointer type, const size, callback prototype, sleepability, object ownership, and acquire/release pairing.
- Formatting and string kfuncs intentionally read from unsafe kernel/user addresses with nofault helpers and hard limits. Bugs here could become information leaks, verifier bypasses, or unexpected faults.
- Capability gating in `bpf_base_func_proto()` must stay aligned with security policy. Misplacing a helper in the wrong capability block could expose privileged operations.
- Architecture differences matter for spinlocks, stack walking, and `bpf_iter_bits` endian handling.

## Test and Build Signals

- Build coverage depends heavily on configuration combinations: `CONFIG_CGROUPS`, `CONFIG_CGROUP_NET_CLASSID`, `CONFIG_KEYS`, `CONFIG_SYSTEM_DATA_VERIFICATION`, `CONFIG_BPF_EVENTS`, `CONFIG_NET`, `CONFIG_DMA_SHARED_BUFFER`, `CONFIG_S390`, `CONFIG_CRASH_DUMP`, queued spinlocks, and architecture BPF spinlock support.
- Compile-time checks include `BUILD_BUG_ON()` size/alignment assertions for UAPI-hidden structs, spinlock layout checks, and fixed assumptions such as `MAX_CLOCKS`.
- Runtime warning signals include `WARN_ON_ONCE()` for violated locking/lifetime assumptions, unknown dynptr types, missing exception state in `bpf_throw`, and invalid list/rbtree ownership.
- Useful behavioral tests would exercise helper prototype availability under BPF token capabilities, timer/workqueue/task-work cancellation races, dynptr read/write/slice on local/ringbuf/skb/xdp/file types, string kfunc fault handling, bprintf format validation, BPF object graph destructor paths, and map release cleanup of timers, workqueues, and task_work fields.
