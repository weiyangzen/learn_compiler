# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_liveness_exp.c

## Purpose
This file is a targeted complexity-limit fixture for verifier liveness analysis. It constructs an intentionally expanding call graph and expects the verifier to reject the program when liveness analysis exceeds its complexity budget.

## Important APIs/Data Structures
The source uses `SEC("?raw_tp")`, `__failure`, `__log_level(2)`, and `__msg`. It defines a chain of static functions `exp_sub1` through `exp_sub7` returning `unsigned long`. Each function combines calls to lower-level functions in a way that grows the liveness exploration space.

## Control Flow
The raw tracepoint entry invokes the top of the expansion chain. The subprogram graph repeatedly calls lower-order subprograms and combines their return values, producing many possible liveness dependencies across call boundaries. The expected verifier path is not successful execution; it is early rejection once the configured liveness complexity limit is exceeded.

## Dependencies
The test depends on BPF subprogram support, verifier liveness propagation across calls, and `bpf_misc.h` annotations. There are no maps or runtime helpers in the core path.

## Integration Points
It integrates with the verifier selftest harness through the expected message `liveness analysis exceeded complexity limit`. The optional raw tracepoint section keeps the program suitable for verifier-only loading without requiring a specific tracepoint attachment.

## Risks
This test is intentionally coupled to verifier complexity heuristics. If the liveness algorithm is optimized or its limit changes, the program may stop failing or may fail with a different message. Simplifying the subprogram chain would remove the intended exponential behavior.

## Test/Build Signals
The expected signal is verifier rejection with log level 2 and the liveness-complexity diagnostic. A successful load would be a regression for this specific fixture unless the test is updated to reflect a verified improvement in complexity handling.
