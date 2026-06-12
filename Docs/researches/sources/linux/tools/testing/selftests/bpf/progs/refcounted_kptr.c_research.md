# Research: sources/linux/tools/testing/selftests/bpf/progs/refcounted_kptr.c

## Purpose

`refcounted_kptr.c` is a refcounted kptr/rbtree/list ownership coverage file in the BPF selftests. It builds BPF bytecode for `tc` and uses `BPF_MAP_TYPE_ARRAY`, `BPF_MAP_TYPE_PERCPU_HASH` to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `.maps`, `tc`.
- Maps/data stores: `BPF_MAP_TYPE_ARRAY`, `BPF_MAP_TYPE_PERCPU_HASH`.
- Callable/program entry points: `less`, `less_a`, `__insert_in_tree_and_list`, `__stash_map_insert_tree`, `__read_from_tree`, `__read_from_list`, `__read_from_unstash`, `rbtree_refcounted_node_ref_escapes`, `rbtree_refcounted_node_ref_escapes_owning_input`, `__stash_map_empty_xchg`, `rbtree_wrong_owner_remove_fail_a1`, `rbtree_wrong_owner_remove_fail_b`, plus 8 more.
- Local types: `node_data`, `map_value`, `node_acquire`.
- External/kfunc symbols: `private`, `INSERT_READ_BOTH`, `INSERT_DOUBLE_READ_AND_DEL`, `INSERT_STASH_READ`.

## Control Flow

At runtime the loader attaches the program sections (`tc`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`, `bpf_obj_new`, `bpf_refcount_acquire`, `bpf_spin_lock`, `bpf_rbtree_add`, `bpf_spin_unlock`, `bpf_obj_drop`, and additional BPF helpers.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`, `bpf/bpf_core_read.h`, `bpf_misc.h`, `bpf_experimental.h`.
- BPF helpers/kfunc-style calls: `bpf_rcu_read_lock`, `bpf_rcu_read_unlock`, `bpf_obj_new`, `bpf_refcount_acquire`, `bpf_spin_lock`, `bpf_rbtree_add`, `bpf_spin_unlock`, `bpf_obj_drop`, `bpf_list_push_front`, `bpf_map_lookup_elem`, `bpf_kptr_xchg`, `bpf_rbtree_first`, `bpf_rbtree_remove`, `bpf_list_pop_front`, plus 2 more.
- The program depends on libbpf map-definition syntax, BTF typing, and kernel support for the listed map kinds.
- It also depends on experimental BPF kfunc support for typed kernel objects, collection nodes, or lock primitives.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`tc`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Lock ordering, unlock-on-all-paths, and helper restrictions are part of the contract; small control-flow edits can change verifier state.
- Allocated BPF objects and refcounted pointers must be released or transferred exactly once, otherwise the verifier will reject or lifetime bugs will be masked.
- CO-RE offsets and probe reads are sensitive to kernel or userspace structure layout changes and must stay bounded.
- Collection-node ownership and root/node BTF annotations must stay consistent; wrong container types are intentionally rejected by some variants.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
- Map signal: userspace-visible maps should contain the expected counters, records, or scratch state after the test scenario, with no stale entries that break repeat runs.
