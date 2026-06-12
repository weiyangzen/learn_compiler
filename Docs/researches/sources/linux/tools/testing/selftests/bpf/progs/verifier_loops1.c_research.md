# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_loops1.c

## Purpose
This file tests verifier loop handling: bounded loops, back-edge recognition, recursion rejection, and infinite-loop detection. It is converted from the legacy verifier loop test set and focuses on small assembly programs whose branch shapes are important.

## Important APIs/Data Structures
The source uses `SEC("xdp")`, `SEC("tracepoint")`, and `SEC("socket")` programs with `__success`, `__failure`, `__retval`, and unprivileged failure annotations. `bpf_get_prandom_u32` provides unknown loop starts or branch conditions. Static naked subprograms are used for recursion and first-instruction back-jump cases.

## Control Flow
Successful cases count to fixed bounds, count from unknown values after verifier-proven range checks, include equality exits, start loops at nonzero instruction offsets, and use forward jumps inside bounded loops. Negative cases encode an infinite loop after a conditional jump, bounded recursion through a subprogram, two-jump and three-jump infinite loops, and tricky back jumps to the first instruction.

## Dependencies
The tests depend on verifier loop detection, bounded-loop exploration, recursion detection, unprivileged back-edge policy, and branch-range reasoning. The inline assembly must remain close to the intended instruction graph.

## Integration Points
The fixture is part of the BPF verifier selftest object set. Program sections select different verifier contexts, but most tests are verifier-only and do not depend on live packet data.

## Risks
Changing labels or branch offsets can accidentally convert an infinite-loop test into a bounded one, or vice versa. Some failures expect broad messages such as `program is too large` or `loop detected`, which can shift if verifier accounting changes.

## Test/Build Signals
Expected pass signals are annotated return values like `4`, `55`, and `123`. Expected failure signals include `program is too large`, `recursive call from`, `loop detected`, and unprivileged `back-edge` rejection.
