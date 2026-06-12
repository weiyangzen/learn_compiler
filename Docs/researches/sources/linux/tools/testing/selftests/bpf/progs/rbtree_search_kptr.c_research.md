# Research: sources/linux/tools/testing/selftests/bpf/progs/rbtree_search_kptr.c

## Purpose

`rbtree_search_kptr.c` is a BPF rbtree kfunc and ownership verifier coverage file in the BPF selftests. It builds BPF bytecode for `syscall` and uses no maps to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `syscall`.
- Maps/data stores: none declared in this file.
- Callable/program entry points: `less`, `rbtree_search_kptr`, `less_r`, `rbtree_search_kptr_ref`, `non_own_ref_kptr_xchg_no_lock`.
- Local types: `node_data`, `tree_node`, `tree_node_ref`.
- External/kfunc symbols: `private`.

## Control Flow

At runtime the loader attaches the program sections (`syscall`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. The main helper path includes `bpf_obj_new`, `bpf_obj_drop`, `bpf_kptr_xchg`, `bpf_spin_lock`, `bpf_rbtree_add`, `bpf_spin_unlock`, `bpf_rbtree_root`, `bpf_rbtree_left`, and additional BPF helpers.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_helpers.h`, `bpf_misc.h`, `bpf_experimental.h`.
- BPF helpers/kfunc-style calls: `bpf_obj_new`, `bpf_obj_drop`, `bpf_kptr_xchg`, `bpf_spin_lock`, `bpf_rbtree_add`, `bpf_spin_unlock`, `bpf_rbtree_root`, `bpf_rbtree_left`, `bpf_rbtree_right`, `bpf_rbtree_first`, `bpf_rbtree_remove`, `bpf_refcount_acquire`.
- It also depends on experimental BPF kfunc support for typed kernel objects, collection nodes, or lock primitives.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`syscall`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Several paths are intentionally negative verifier cases; making them load successfully, or changing the expected diagnostic, can hide verifier regressions.
- Lock ordering, unlock-on-all-paths, and helper restrictions are part of the contract; small control-flow edits can change verifier state.
- Allocated BPF objects and refcounted pointers must be released or transferred exactly once, otherwise the verifier will reject or lifetime bugs will be masked.
- Collection-node ownership and root/node BTF annotations must stay consistent; wrong container types are intentionally rejected by some variants.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Verifier signal: expected-failure programs should fail with the annotated message or expected rejection path, while success companions continue to load.
