# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_tailcall.c

## Purpose
This small file verifies that the verifier rejects `bpf_tail_call` when the map argument is not a program-array map. It is a focused negative test for helper argument map-type checking.

## Important APIs/Data Structures
It defines `map_array`, a one-entry `BPF_MAP_TYPE_ARRAY` with `__u32` keys and values. The single socket program calls `bpf_tail_call` with this array map instead of a `BPF_MAP_TYPE_PROG_ARRAY`.

## Control Flow
The program loads `map_array` into `r2`, sets key `r3` to zero, calls `bpf_tail_call`, and exits. The body is expected not to pass verification because the helper argument type is invalid.

## Dependencies
The file depends on `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, and `bpf_misc.h`. It depends on the verifier's helper prototype enforcement for `bpf_tail_call`.

## Integration Points
It integrates with generic verifier helper argument checking and map-type validation. It complements runtime tail-call tests by covering the load-time rejection path.

## Risks
There is little control-flow complexity, but the expected diagnostic text can change if helper validation errors are reworded. Accidentally changing the map to a prog array would invalidate the purpose of the test.

## Test/Build Signals
The expected signal is verifier failure with `expected prog array map for tail call`; unprivileged mode should fail as well. The object includes a GPL license section but does not require helper execution.
