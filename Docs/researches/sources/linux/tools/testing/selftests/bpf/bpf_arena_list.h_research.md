# Research: sources/linux/tools/testing/selftests/bpf/bpf_arena_list.h

## Purpose
Supplies intrusive singly-headed list primitives for objects stored in BPF arena address space.

## Important APIs/data structures
Defines `arena_list_node_t`, `arena_list_head_t`, `list_entry`, `list_entry_safe`, `list_for_each_entry`, `list_add_head`, `__list_del`, and `list_del`.

## Control flow
List insertion updates `next`, previous-pointer back references, and head using `WRITE_ONCE` with arena casts. Deletion patches the previous link and next node's `pprev`, then poisons the removed node. Iteration uses `can_loop`/`cond_break` compatibility so BPF bounded-loop constraints can be satisfied.

## Dependencies
Includes `bpf_arena_common.h`; BPF builds rely on arena address-space handling, while non-BPF builds get iterator stubs.

## Integration points
Used by `bpf_arena_htab.h` and other arena data structures needing deletion-safe traversal.

## Risks
Pointer address-space casts are subtle and verifier-sensitive. The list is not concurrency-safe by itself. Poison constants are low sentinel addresses and are for bug detection, not memory safety.

## Test/build signals
Valid use compiles in BPF programs and permits list traversal/update without verifier complaints.
