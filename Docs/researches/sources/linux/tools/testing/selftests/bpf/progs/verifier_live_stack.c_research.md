# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_live_stack.c

## Purpose
This large verifier fixture validates stack liveness analysis, stack use/def logging, cross-frame stack propagation, and call/callback interactions. It is a regression suite for cases where verifier pruning can become unsound if stack slots, spilled frame pointers, helper arguments, or subprogram arguments are treated as dead too early.

## Important APIs/Data Structures
The file declares a hash `map` and an array `array_map_8b`, plus later program-array support for tail-call scenarios. Programs use `SEC("socket")`, `__log_level(2)`, `__flag(BPF_F_TEST_STATE_FREQ)`, expected `__msg` fragments, and naked assembly. Helper and kfunc dependencies include `bpf_get_prandom_u32`, `bpf_map_lookup_elem`, `bpf_loop`, `bpf_tail_call`, `bpf_snprintf`, and iterator kfuncs `bpf_iter_num_new/next/destroy`.

## Control Flow
The suite starts with simple stack read/write liveness checks, then adds caller-to-callee argument tracking, conditional writes, and read-before-write detection. Middle sections exercise subprogram call chains, callbacks, dynamic `bpf_loop` callbacks, stack use/def summaries, and pruning across map lookup paths. Later sections focus on ancestor-frame propagation, spilled frame-pointer dereferences, merged nonlocal live slots, imprecise destination spills, load-acquire behavior, and joins where stack offsets become multi-valued or imprecise.

## Dependencies
The tests depend on verifier internals that classify stack slots as use, def, half-slot, must-write, parent/ancestor reference, or imprecise argument. They also depend on exact helper side effects: helper calls clobber registers, map lookups return nullable map values, array-map zero keys are value sensitive, and `bpf_loop` callbacks create nested call contexts.

## Integration Points
This file integrates tightly with verifier logging. Many cases are `__success` only if log lines show the expected `use:` or `def:` stack masks. Others intentionally fail when a stale or imprecise stack state could allow unsafe dereference of a scalar or `map_value_or_null`.

## Risks
Log-format churn is a major maintenance risk. These tests also encode subtle verifier invariants; changing a branch, stack offset, or helper argument can invalidate the bug scenario. Because some tests rely on state frequency, pruning heuristic changes can alter expected paths without changing user-visible safety.

## Test/Build Signals
Build success must be paired with verifier log matching. Key signals include stack use/def summaries, `R0 invalid mem access 'scalar'`, `R0 invalid mem access 'map_value_or_null'`, `R1 type=scalar expected=map_ptr`, and successful messages proving live stack slots are preserved across subprogram and callback boundaries.
