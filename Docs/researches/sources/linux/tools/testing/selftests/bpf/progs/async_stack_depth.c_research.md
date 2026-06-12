# Research: sources/linux/tools/testing/selftests/bpf/progs/async_stack_depth.c

## Purpose
Provides negative verifier tests for combined stack depth across pseudo calls and asynchronous timer callbacks.

## Important APIs/Data Structures
Defines hash map `hmap` whose value `struct hmap_elem` contains `struct bpf_timer`. Uses noinline `timer_cb` and `bad_timer_cb`, volatile stack buffers, `bpf_map_lookup_elem`, and `bpf_timer_set_callback`.

## Control Flow
`pseudo_call_check()` allocates stack space, looks up a timer element, calls `timer_cb`, and sets it as callback; it is annotated to fail because combined stack depth is too large. `async_call_root_check()` sets `bad_timer_cb`, which itself has a large stack and calls `timer_cb`, also expecting verifier failure.

## Dependencies
Depends on `vmlinux.h`, `bpf_helpers.h`, `bpf_misc.h`, timer helper support, and verifier annotation macros `__failure`/`__msg`.

## Integration Points
Integrates BPF timer callback verification with stack-depth accounting in the generated selftest loader.

## Risks
Expected verifier message substring must stay stable. Stack-size constants are tuned to exceed verifier limits.

## Test/Build Signals
Success means both programs fail load with a verifier message containing `"combined stack size of 2 calls is"`.
