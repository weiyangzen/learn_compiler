# Research: sources/linux/kernel/bpf/map_iter.c

## Purpose
This file registers BPF iterator targets for maps and map elements, and provides a kfunc for summing per-CPU element counters. It lets iterator BPF programs inspect global BPF maps and, for supported map types, elements of a specific attached map.

## Important APIs/Data Structures
The iterator-private state is `struct bpf_iter_seq_map_info` with a `map_id` cursor. Iterator contexts include `struct bpf_iter__bpf_map` and the generated `bpf_iter__bpf_map_elem` context from iterator infrastructure. Public helpers include `bpf_iter_map_show_fdinfo()`, `bpf_iter_map_fill_link_info()`, and kfunc `bpf_map_sum_elem_count()`.

## Control Flow
The `seq_operations` start and next callbacks use `bpf_map_get_curr_or_next()` to acquire maps by increasing ID and release the previous map with `bpf_map_put()`. Show constructs iterator metadata and runs the attached iterator program; stop either runs the terminal in-stop callback or releases the map. Map-element attachment validates a user map fd, accepts only hash, LRU hash, array, and per-CPU variants, checks verifier-reported max key/value access against the map sizes, and stores the map in iterator aux state until detach.

## Dependencies
The file depends on BPF iterator core registration, BPF map reference helpers, `seq_file`, BTF IDs, verifier access metadata, and per-CPU element counters.

## Integration Points
Late init registers the `bpf_map` and `bpf_map_elem` iterator targets. Preload iterator programs use the map target for bpffs debug output. The kfunc set is registered for `BPF_PROG_TYPE_UNSPEC`, making `bpf_map_sum_elem_count()` available to BPF programs that pass kfunc checks.

## Risks
Iterator lifetime must balance each acquired map reference. Attachment access checks must correctly account for per-CPU value expansion or iterator programs could read beyond available data. Unsupported map types are rejected; extending iterator coverage requires matching traversal implementation elsewhere.

## Test/Build Signals
Build signals include BTF ID generation and iterator core symbols. Runtime tests should verify iterator registration, fdinfo/link-info reporting, map refcount release on stop, access-limit rejection, per-CPU count aggregation, and bpffs preload map output.
