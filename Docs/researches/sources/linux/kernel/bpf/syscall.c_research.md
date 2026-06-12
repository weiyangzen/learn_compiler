# Research: sources/linux/kernel/bpf/syscall.c

## Purpose

`syscall.c` is the central implementation of the `bpf()` syscall and in-kernel `kern_sys_bpf()` entry point. It dispatches BPF commands, creates and manages BPF maps/programs/links/tokens/BTF fds, enforces capability and LSM checks, coordinates IDR-based object discovery, and exposes object metadata through fdinfo and `BPF_OBJ_GET_INFO_BY_FD`.

## Important APIs/Data Structures

- Syscall entry: `SYSCALL_DEFINE3(bpf)`, internal `__sys_bpf()`, and exported `kern_sys_bpf()`.
- Object registries: `prog_idr`, `map_idr`, and `link_idr` with spinlocks.
- File operations: `bpf_map_fops`, `bpf_prog_fops`, `bpf_link_fops`, `bpf_link_fops_poll`, and integration with `bpf_token_fops`/`btf_fops`.
- Map lifecycle APIs: `map_create()`, map element operations, batch operations, `bpf_map_new_fd()`, `bpf_map_put()`, `bpf_map_inc*()`, BTF record helpers, mmap/freeze support, and memcg-aware allocation helpers.
- Program lifecycle APIs: `bpf_prog_load()`, `bpf_prog_new_fd()`, `bpf_prog_put()`, `bpf_prog_get*()`, ID lookup, stats, audit, signature verification, attach-type validation, and verifier invocation.
- Link lifecycle APIs: `bpf_link_init*()`, `bpf_link_prime()`, `bpf_link_settle()`, `bpf_link_cleanup()`, `bpf_link_put()`, `bpf_link_get_from_fd()`, ID lookup, detach, update, and info paths.
- Attach dispatchers connect to cgroup, sockmap, lirc, flow dissector, TCX, netkit, tracing/trampoline, raw tracepoint, perf, XDP, netfilter, iterator, kprobe multi, and uprobe multi implementations.
- Sysctls: `unprivileged_bpf_disabled` and `bpf_stats_enabled`.

## Control Flow

`__sys_bpf()` first checks that unknown user attributes are zero, copies the requested `union bpf_attr`, runs the top-level `security_bpf()` hook, and dispatches by `enum bpf_cmd`. Each command validates its own active attribute range with `CHECK_ATTR()`, checks flags and fd types, acquires object references, performs the operation, and releases references on failure paths.

Map creation validates type, flags, NUMA node, optional token delegation, capabilities, map-specific allocation checks, BTF key/value metadata, special value fields, optional exclusive program hash, and LSM creation policy. It allocates an ID before returning an fd, making the map discoverable, so fd allocation failure must use `bpf_map_put_with_uref()`. Element operations copy keys/values from user or kernel pointers, enforce fd read/write permissions, account writable activity for freeze/mmap interactions, call map ops under the right RCU/instrumentation context, and wait for map-in-map program readers when needed.

Program load validates flags, token delegation, unprivileged policy, instruction count, required capabilities by program type, attach target references, license, optional signature, device binding, program type ops, name, LSM policy, verifier result, insn-array readiness, ID allocation, kallsyms/perf/audit notifications, and finally fd installation. Once a program ID is allocated, failures use the public put path because concurrent ID lookups can have taken references.

Link creation gets the program fd, validates the attach type, and dispatches to link-specific attach code. Generic link priming preallocates fd, ID, and anon inode before target attachment; settling publishes ID and fd after attachment succeeds. Link release invokes the link ops release callback, chooses the appropriate RCU/SRCU/RCU Tasks Trace deallocation delay, and then drops the program reference and frees link memory.

`BPF_OBJ_GET_INFO_BY_FD` identifies fd type by file operations and forwards to program, map, BTF, link, or token info helpers. `kern_sys_bpf()` lets kernel callers use a restricted command set and includes a special syscall-program test-run path under JIT support.

## Dependencies

This file depends on almost every BPF subsystem: verifier, BTF, map implementations, program ops tables from `linux/bpf_types.h`, bpffs object pinning, LSM hooks, audit, perf events, tracepoints, ftrace/trampolines, cgroups, networking attach backends, memcg, RCU variants, fd and anon inode infrastructure, and sysctl. It also integrates with `token.c`, `tcx.c`, `trampoline.c`, `task_iter.c`, and `sysfs_btf.c` indirectly through their exported hooks and shared BTF/BPF object types.

## Integration Points

Userspace integrates through `bpf()` command semantics and fd-based object APIs. Kernel-internal callers use exported helpers such as `bpf_map_get()`, `bpf_prog_get_type_dev()`, `bpf_link_get_from_fd()`, `kern_sys_bpf()`, and object ID iterators. Attach command dispatch is the main integration point for backend files: TCX attach/query goes to `tcx.c`, tracing links go to trampolines, iterator links go to iterator registration, and BTF fd creation/info goes to BTF core.

## Risks

The highest-risk areas are reference lifetime after ID publication, capability/token fallback semantics, user attribute versioning, and link cleanup after partially successful attach. Map value BTF fields require correct destructor, uptr pin/unpin, and RCU behavior. Program load failure paths differ before and after verifier/ID publication. Info paths must avoid leaking raw JIT addresses or instructions to callers without sufficient privilege. Attach dispatch must keep program type, expected attach type, and backend-specific flags aligned or it can attach programs to incompatible hooks.

## Test/Build Signals

Broad BPF selftests are the primary signal: map create/update/delete/freeze/mmap/batch, program load/verify/fd-by-id/info, token-gated map/prog/BTF commands, link create/update/detach/fd-by-id/info, raw tracepoint/perf/tracing/iterator attach paths, and sysctl behavior. Build signals include config-gated coverage for perf events, networking, cgroups, sysctl, JIT, BTF, and architecture trampoline support. Negative tests should cover unknown nonzero attr tails, unsupported flags, wrong fd file operations, insufficient capabilities, and cleanup after backend attach failure.
