# Research: sources/linux/kernel/bpf/cgroup_iter.c

## Purpose

`cgroup_iter.c` registers the BPF iterator target for cgroups and implements open-coded cgroup CSS iterator kfuncs. It lets BPF iterator programs walk descendants, ancestors, self, or direct children of a cgroup and present each visited cgroup through seq-file based iterator infrastructure.

## Important APIs/Data Structures

- `struct bpf_iter__cgroup`: BPF-visible iterator context with `meta` and nullable `struct cgroup *`.
- `struct cgroup_iter_priv`: per-seq private state containing `start_css`, `visited_all`, `terminate`, and traversal `order`.
- Seq operations: `cgroup_iter_seq_start()`, `cgroup_iter_seq_next()`, `cgroup_iter_seq_stop()`, `cgroup_iter_seq_show()`.
- Attach/detach callbacks: `bpf_iter_attach_cgroup()` and `bpf_iter_detach_cgroup()`.
- Metadata callbacks: `bpf_iter_cgroup_show_fdinfo()` and `bpf_iter_cgroup_fill_link_info()`.
- Kfunc iterator API: `bpf_iter_css_new()`, `bpf_iter_css_next()`, and `bpf_iter_css_destroy()`.

## Control Flow

At late init, `bpf_cgroup_iter_init()` fills the BTF id for `struct cgroup` and registers `bpf_cgroup_reg_info`. Link creation calls `bpf_iter_attach_cgroup()`, which validates traversal order, accepts either fd or id but not both, and defaults to `/` when neither is supplied. Per-read initialization in `cgroup_iter_seq_init()` takes an extra CSS reference and copies the requested order.

`cgroup_iter_seq_start()` locks the cgroup hierarchy and rejects attempts to continue a partially consumed traversal after the first read session with `-EOPNOTSUPP`. It selects the first CSS based on traversal order. `cgroup_iter_seq_next()` advances with `css_next_descendant_pre()`, `css_next_descendant_post()`, parent links, or `css_next_child()`. `__cgroup_iter_seq_show()` skips dead cgroups, builds the BPF context, runs the iterator program, and treats any nonzero return as early termination. `cgroup_iter_seq_stop()` unlocks and, when iteration naturally ends, invokes the program once with a NULL cgroup for post-processing.

The kfunc path stores an opaque `struct bpf_iter_css_kern` inside `struct bpf_iter_css`, validates flags on `new`, advances similarly on `next`, and has an empty destroy callback.

## Dependencies

This file depends on cgroup traversal and lifetime helpers from `<linux/cgroup.h>` and `../cgroup/cgroup-internal.h`, BTF id registration from `<linux/btf_ids.h>`, seq-file iteration, and the generic BPF iterator registration API. The seq callbacks assume `cgroup_mutex` locking through `cgroup_lock()`/`cgroup_unlock()`.

## Integration Points

`bpf_cgroup_reg_info` registers the `"cgroup"` iterator target with `BPF_ITER_RESCHED` and one context argument typed as `PTR_TO_BTF_ID_OR_NULL | PTR_TRUSTED`. Link fdinfo reports the cgroup path in the caller's cgroup namespace and the traversal order. Link-info reporting exposes cgroup id and order to userspace. The kfunc iterator API is available to BPF programs that use open-coded CSS traversal.

## Risks

The seq iterator supports only one complete read session; consumers that emit more than the seq buffer can hold receive `-EOPNOTSUPP` on later reads. Iteration runs with `cgroup_mutex` held while invoking BPF, so program behavior must not violate locking expectations. The NULL final callback runs from `stop`, so programs must handle nullable cgroup pointers. The kfunc iterator does not take CSS references itself and relies on verifier/trusted-pointer and surrounding lifetime constraints.

## Test/Build Signals

Build signals require BPF iterator and cgroup internals. Runtime tests should cover fd, id, and root default attachment; all five traversal modes; early termination by nonzero BPF return; dead cgroup skipping; fdinfo/link-info output; incomplete multi-read behavior; final NULL callback; and kfunc flag validation plus next-order correctness.
