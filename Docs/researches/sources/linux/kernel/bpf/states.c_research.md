# Research: sources/linux/kernel/bpf/states.c

## Purpose
This file implements verifier state pruning, equivalence, liveness cleanup, precision propagation, and loop/SCC handling for the BPF verifier. Its central job is to decide when the current verifier state is already covered by a previously explored safe state, while preserving enough metadata to keep pointer, scalar, stack, reference, iterator, callback, and loop behavior sound.

## Important APIs and Data Structures
The public entry points are `bpf_is_state_visited()` and `bpf_update_branch_counts()`. Internally it works with `struct bpf_verifier_state`, `struct bpf_verifier_state_list`, `struct bpf_func_state`, `struct bpf_reg_state`, `struct bpf_idmap`, `struct bpf_scc_callchain`, `struct bpf_scc_visit`, and `struct bpf_scc_backedge`. Important helpers include `states_equal()`, `func_states_equal()`, `regsafe()`, `stacksafe()`, `refsafe()`, `clean_verifier_state()`, `maybe_enter_scc()`, `maybe_exit_scc()`, and `propagate_backedges()`.

## Control Flow
`bpf_is_state_visited()` first decides whether a new checkpoint is warranted, cleans dead register and stack state, then scans the explored-state list for the current instruction. Active branch states are checked for iterator convergence, may-goto convergence, callback convergence, or exact infinite-loop detection. Completed states are compared with `states_equal()`, using stricter range comparison when read marks are incomplete inside SCCs. On a hit it propagates precision from the old state and may add an SCC backedge for later fixed-point propagation. On a miss it increments miss counters, evicts low-value states to a free list, and may save a copy of the current state as a new checkpoint. `bpf_update_branch_counts()` walks parent links as branches finish, exits SCC visits, frees eligible verifier states, and triggers backedge propagation when an SCC visit completes.

## Dependencies
The file depends on core verifier structures and helpers from `<linux/bpf_verifier.h>` and `<linux/filter.h>`, including register marking, stack liveness queries, jump history, SCC metadata in instruction auxiliary data, verifier logging, state copy/free routines, iterator metadata, callback detection, precision marking, and explored-state list storage.

## Integration Points
The main verifier loop calls `bpf_is_state_visited()` at pruning/checkpoint points and `bpf_update_branch_counts()` when paths complete. SCC bookkeeping relies on precomputed `insn_aux_data[].scc` values and frame callsite indices. Precision and liveness propagation integrates with `bpf_mark_chain_precision()`, `bpf_live_stack_query_init()`, and parent-state links. Reference safety integrates lock, resilient-lock, IRQ, RCU, and acquired-reference verifier state, making this file part of kfunc resource correctness as well as general pruning.

## Risks
State equivalence is security-sensitive: accepting a current state under an insufficiently strict old state can hide unsafe memory access or pointer leaks, while rejecting too often can cause verifier complexity explosions. Scalar ID mapping, `BPF_ADD_CONST` handling, stack half-slot cleanup, dynptr/iterator/IRQ stack slots, and reference IDs all have special cases that must stay synchronized with verifier semantics. SCC backedge propagation keeps parent states alive until read and precision marks reach a fixed point; premature freeing or missing callchain distinction can invalidate parent links. Iterator and may-goto convergence intentionally bypass some infinite-loop heuristics, so exactness levels must remain correct.

## Test and Build Signals
Build coverage requires verifier SCC fields, iterator state support, precision-marking helpers, and live-stack query helpers. Runtime signals include stable verifier pruning metrics (`total_states`, `peak_states`, `max_states_per_insn`), correct rejection of true infinite loops, successful convergence of bounded loops, iterators, callbacks, and may-goto paths, preservation of precise scalar requirements through pruning, correct handling of stack spills and special stack slots, and selftests that exercise reference/lock equivalence including resilient lock reference types.
