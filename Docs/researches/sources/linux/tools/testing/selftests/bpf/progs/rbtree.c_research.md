# Research: sources/linux/tools/testing/selftests/bpf/progs/rbtree.c

## Purpose

`rbtree.c` is a BPF rbtree kfunc and ownership verifier coverage file in the BPF selftests. It builds BPF bytecode for `tc` and uses no maps to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `tc`.
- Maps/data stores: none declared in this file.
- Callable/program entry points: `less`, `__add_three`, `rbtree_add_nodes`, `rbtree_add_nodes_nested`, `rbtree_add_and_remove`, `rbtree_add_and_remove_array`, `rbtree_first_and_remove`, `rbtree_api_release_aliasing`.
- Local types: `node_data`, `root_nested_inner`, `root_nested`.
- External/kfunc symbols: `private`.
- Observable globals: `less_callback_ran`, `removed_key`, `first_data`.

## Control Flow

At runtime the loader attaches the program sections (`tc`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_obj_new`, `bpf_obj_drop`, `bpf_spin_lock`, `bpf_rbtree_add`, `bpf_spin_unlock`, `bpf_rbtree_remove`, `bpf_rbtree_first`.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`, `bpf/bpf_core_read.h`, `bpf_experimental.h`.
- BPF helpers/kfunc-style calls: `bpf_obj_new`, `bpf_obj_drop`, `bpf_spin_lock`, `bpf_rbtree_add`, `bpf_spin_unlock`, `bpf_rbtree_remove`, `bpf_rbtree_first`.
- It also depends on experimental BPF kfunc support for typed kernel objects, collection nodes, or lock primitives.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`tc`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Lock ordering, unlock-on-all-paths, and helper restrictions are part of the contract; small control-flow edits can change verifier state.
- Allocated BPF objects and refcounted pointers must be released or transferred exactly once, otherwise the verifier will reject or lifetime bugs will be masked.
- Collection-node ownership and root/node BTF annotations must stay consistent; wrong container types are intentionally rejected by some variants.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Runtime signal: the corresponding userspace selftest should attach the program, exercise the kernel hook, and observe the expected map/global/perf/ringbuf state changes.
