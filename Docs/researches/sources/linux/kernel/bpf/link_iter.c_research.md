# Research: sources/linux/kernel/bpf/link_iter.c

## Purpose

`link_iter.c` implements the BPF iterator target `"bpf_link"`. It lets BPF iterator programs walk live `struct bpf_link` objects, receiving each link as a nullable BTF pointer in the iterator context. The file is compact and primarily wires BPF link ID traversal into the generic BPF iterator seq_file framework.

## Important APIs and Data Structures

- `struct bpf_iter_seq_link_info` stores the current `link_id` cursor in seq private data.
- `bpf_link_seq_start()` obtains the current or next link with `bpf_link_get_curr_or_next()`.
- `bpf_link_seq_next()` advances the cursor, releases the previous link with `bpf_link_put()`, and obtains the next link.
- `struct bpf_iter__bpf_link` is the BPF-visible iterator context containing `struct bpf_iter_meta *` and `struct bpf_link *`.
- `DEFINE_BPF_ITER_FUNC(bpf_link, ...)` defines the iterator program signature.
- `__bpf_link_seq_show()` runs the attached BPF iterator program for a link or final NULL stop event.
- `bpf_link_seq_ops`, `bpf_link_seq_info`, and `bpf_link_reg_info` describe the seq operations and target registration.
- `btf_bpf_link_id` supplies the BTF ID for `struct bpf_link`.

## Control Flow

Iteration starts with `bpf_link_seq_start()`, which reads the private `link_id` cursor and asks BPF link core for the current or next available link. If the first position is zero, it advances the seq position so repeated starts do not re-emit the same initial object. Each returned link carries a reference acquired by `bpf_link_get_curr_or_next()`.

`bpf_link_seq_show()` delegates to `__bpf_link_seq_show()` with `in_stop=false`. That helper builds `struct bpf_iter_meta`, attaches the current seq_file, obtains the iterator BPF program with `bpf_iter_get_info()`, and calls `bpf_iter_run_prog()` with a `struct bpf_iter__bpf_link` context.

`bpf_link_seq_next()` increments both `*pos` and `info->link_id`, releases the current link reference, and gets the next available link. `bpf_link_seq_stop()` releases the last non-NULL link reference. If the iterator stopped with a NULL element, it invokes the BPF iterator program in stop mode so programs can emit final output.

At `late_initcall`, `bpf_link_iter_init()` fills the BTF ID in the target's context argument metadata and registers `"bpf_link"` through `bpf_iter_reg_target()`.

## Dependencies

The file depends on BPF link reference and ID traversal APIs, BPF iterator registration and execution APIs, seq_file, BTF ID generation, and file/filter headers for BPF program execution context. It assumes `bpf_link_get_curr_or_next()` returns links with references that must be released by `bpf_link_put()`.

## Integration Points

- Integrates with the global BPF iterator framework via `bpf_iter_reg_target()`.
- Integrates with BPF link core through `bpf_link_get_curr_or_next()` and `bpf_link_put()`.
- Integrates with iterator program loading through the generated `bpf_iter__bpf_link` context signature.
- Can be exposed through generic BPF iterator file operations, including pinned iterator links in bpffs.

## Risks

- Reference symmetry is the main correctness risk: every non-NULL link returned by start or next must be released either in next or stop.
- The cursor is a monotonically increasing link ID. Concurrent link creation/deletion can affect exactly which links are observed, depending on `bpf_link_get_curr_or_next()` semantics.
- Final NULL callback behavior depends on stop being called with `v == NULL`; iterator programs may rely on this for trailers or cleanup output.
- The context argument is nullable but not marked trusted in this file, so verifier expectations must match the registration metadata.

## Test and Build Signals

- Build requires BPF iterator support and BTF ID availability for `struct bpf_link`.
- Runtime success is signaled by successful `late_initcall` registration of the `"bpf_link"` target.
- Useful tests include iterating with zero, one, and many live links; closing links during iteration; verifying references are dropped; checking final NULL callback execution; and validating iterator output through a bpffs-pinned iterator link.
