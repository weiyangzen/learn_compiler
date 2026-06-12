# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_iterating_callbacks.c

## Purpose
This file stress-tests verifier state handling for iterating callbacks and bounded loops. It covers `bpf_loop`, map iteration, user ringbuf drain, `bpf_find_vma`, may-goto instructions, conditional breaks, numeric iterators, and range merging across repeated callback invocations.

## Important APIs/Data Structures
It defines an array map, a user ring buffer map, `buf_context`, `num_context`, `iter_limit_bug_ctx`, scalar globals such as `zero`, arrays, and a small map for later tests. APIs include `bpf_loop`, `bpf_for_each_map_elem`, `bpf_user_ringbuf_drain`, `bpf_find_vma`, `bpf_get_current_task_btf`, and numeric iterator kfuncs `bpf_iter_num_new/next/destroy`.

## Control Flow
Callback tests mutate context across possible iterations, deliberately creating safe and unsafe states on zero, first, or later iterations. Later sections validate iteration limits, nested loops, may-goto control flow, conditional breaks around normal loops, loops inside numeric iterators, and scalar range convergence when adding constants across branches.

## Dependencies
The source depends on verifier callback-state modeling, loop bound accounting, may-goto instruction support, numeric iterator kfuncs, and helper/kfunc prototypes for map, ringbuf, VMA, and task operations. It uses `BPF_F_TEST_STATE_FREQ` in state-sensitive cases.

## Integration Points
The harness checks successes and expected verifier failures across many program sections. This file integrates directly with the verifier's state pruning, callback context merging, and loop convergence logic.

## Risks
Small changes in state equivalence, loop widening, or callback iteration limits can flip outcomes. Tests that involve may-goto and nested iterators are especially sensitive to verifier complexity heuristics.

## Test/Build Signals
Passing signals include accepted safe iteration patterns and rejected unsafe memory or out-of-bounds states that appear only after callback iteration. State-frequency flagged tests should still converge and match expected diagnostics.
