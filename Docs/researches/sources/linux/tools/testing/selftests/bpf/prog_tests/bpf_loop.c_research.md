# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/bpf_loop.c

## Purpose

This file validates the `bpf_loop` helper across normal iteration, early stop, null callback context, invalid flags, nested loops, non-constant callback selection, and stack/map interactions.

## Important APIs/data structures

- Skeleton: `bpf_loop`.
- Program attachment API: `bpf_program__attach()`.
- BPF maps through `bpf_map__fd()`, `bpf_map_update_elem()`, and `bpf_map_lookup_elem()`.
- Skeleton state: `.bss` fields such as `nr_loops`, `nr_loops_returned`, `g_output`, `err`, `nested_callback_nr_loops`, `callback_selector`, and `pid`; `.data` field `stop_index`.

## Control flow

`test_bpf_loop()` loads the skeleton, sets `.bss->pid` to the current process, and runs named subtests. Each subtest attaches one BPF program and uses `usleep(1)` to allow the attached program to run. `check_nr_loops()` tests zero loops, 500 loops, and the over-limit `-E2BIG` case. `check_callback_fn_stop()` verifies callback return value `1` stops iteration. `check_null_callback_ctx()` verifies a null context is accepted. `check_invalid_flags()` expects `-EINVAL`. `check_nested_calls()` multiplies expected callback counts across nested loops. `check_non_constant_callback()` changes a selector and expects different callbacks to update output. `check_stack()` populates a map and verifies the BPF loop updates each value.

## Dependencies

The file depends on `test_progs.h`, `network_helpers.h` only for included test infrastructure, and `bpf_loop.skel.h`. Runtime behavior depends on BPF program attachment triggering in the current process as filtered by `.bss->pid`.

## Integration points

The exported entrypoint is `test_bpf_loop()`. It integrates with the BPF selftest harness through subtests and uses skeleton `.bss` fields as the observable contract for helper return values and callback side effects.

## Risks

The tests rely on a very short sleep after program attachment. If the attached trigger path is delayed or filtered incorrectly, `.bss` observations may race. The stack/map test uses fixed keys 1 through 12, so BPF map definition changes must preserve compatible key/value types and capacity.

## Test/build signals

Build success requires the `bpf_loop` skeleton. Runtime success is indicated by all subtests passing expected loop counts, sums, error codes, and map value increments.
