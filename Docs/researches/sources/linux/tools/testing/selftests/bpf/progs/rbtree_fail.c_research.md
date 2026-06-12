# Research: sources/linux/tools/testing/selftests/bpf/progs/rbtree_fail.c

## Purpose

`rbtree_fail.c` is a BPF rbtree kfunc and ownership verifier coverage file in the BPF selftests. It builds BPF bytecode for `?tc` and uses no maps to expose verifier behavior or runtime observations to the userspace test harness.

## Important APIs and Data Structures

- Attachment sections: `?tc`.
- Maps/data stores: none declared in this file.
- Callable/program entry points: `less`, `rbtree_api_nolock_add`, `rbtree_api_nolock_remove`, `rbtree_api_nolock_first`, `rbtree_api_remove_unadded_node`, `rbtree_api_remove_no_drop`, `rbtree_api_add_to_multiple_trees`, `rbtree_api_use_unchecked_remove_retval`, `rbtree_api_add_release_unlock_escape`, `rbtree_api_first_release_unlock_escape`, `less__bad_fn_call_add`, `less__bad_fn_call_remove`, plus 5 more.
- Local types: `node_data`.
- External/kfunc symbols: `private`.

## Control Flow

At runtime the loader attaches the program sections (`?tc`). Each entry point validates the provided context, uses CO-RE or helper calls to read kernel/user state, updates globals or maps for the harness, and returns the program-type-specific pass/drop/status value. Optional sections prefixed with `?` are expected to be load-tested for either success or verifier rejection depending on the subtest. The main helper path includes `bpf_obj_new`, `bpf_rbtree_add`, `bpf_spin_lock`, `bpf_spin_unlock`, `bpf_rbtree_remove`, `bpf_rbtree_first`, `bpf_obj_drop`.

## Dependencies

- Includes: `vmlinux.h`, `bpf/bpf_tracing.h`, `bpf/bpf_helpers.h`, `bpf/bpf_core_read.h`, `bpf_experimental.h`, `bpf_misc.h`.
- BPF helpers/kfunc-style calls: `bpf_obj_new`, `bpf_rbtree_add`, `bpf_spin_lock`, `bpf_spin_unlock`, `bpf_rbtree_remove`, `bpf_rbtree_first`, `bpf_obj_drop`.
- It also depends on experimental BPF kfunc support for typed kernel objects, collection nodes, or lock primitives.

## Integration Points

The file integrates with the BPF selftest harness as a skeleton/object whose sections (`?tc`) are attached by the matching userspace test. Maps and globals provide the observation channel for assertions, while expected-failure sections encode verifier diagnostics where applicable.

## Risks

- Several paths are intentionally negative verifier cases; making them load successfully, or changing the expected diagnostic, can hide verifier regressions.
- Lock ordering, unlock-on-all-paths, and helper restrictions are part of the contract; small control-flow edits can change verifier state.
- Allocated BPF objects and refcounted pointers must be released or transferred exactly once, otherwise the verifier will reject or lifetime bugs will be masked.
- Collection-node ownership and root/node BTF annotations must stay consistent; wrong container types are intentionally rejected by some variants.

## Test and Build Signals

- Build signal: the object must compile through the BPF selftest build with clang/libbpf CO-RE, preserving section names, BTF, map definitions, and GPL license metadata where required.
- Verifier signal: expected-failure programs should fail with the annotated message or expected rejection path, while success companions continue to load.
