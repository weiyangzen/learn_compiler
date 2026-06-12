# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_scalar_ids.c

## Purpose
This file exercises verifier scalar-ID tracking, linked-register precision propagation, state pruning, and subregister definition handling. It focuses on when scalar copies should share an ID, when links should be broken, and how precise marking should backtrack through registers, stack spills, and nested subprogram frames.

## Important APIs/Data Structures
The suite is mostly `SEC("socket")` naked inline BPF assembly using selftest metadata such as `__log_level(2)`, `__msg`, `__success`, `__failure`, and `__retval`. It defines helper subprograms including `precision_many_frames__foo`, `precision_many_frames__bar`, and `precision_stack__foo` to force inter-frame precision tracking. The important data structures are verifier-internal states represented indirectly through expected log lines: scalar IDs, parent states, frame stacks, and subregister definitions.

## Control Flow
Early tests copy `r0` into several registers, compare linked registers against constants or each other, and then use those values in pointer arithmetic against the stack pointer to force precise bounds. Later tests intentionally break links with register reassignment, stack spills, or subregister writes, then verify whether the log shows the correct parent state. Multi-frame tests call nested subprograms and expect precise marking to walk through frame 0, frame 1, and frame 2. Final cases check that constants do not get scalar IDs, unique old/current scalar IDs are ignored during safe state comparison when appropriate, and subregister definitions do not accidentally preserve stale linked-register precision.

## Dependencies
The file depends on `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, and `bpf_misc.h`. It depends heavily on the verifier log format because many tests assert exact or partial `mark_precise`, `parent state`, `safe`, and `processed ... insns` messages.

## Integration Points
It is consumed by the verifier selftest harness as a set of socket-filter programs. The tests integrate with verifier internals around `regsafe`, scalar ID assignment, precision propagation, pruning, and 32-bit subregister state. They are regression tests for optimizer/verifier changes rather than functional packet-processing programs.

## Risks
Expected log strings are inherently sensitive to verifier logging changes, instruction scheduling, or changed precision-walk diagnostics. Because the file uses naked assembly and hard-coded instruction indexes, small source edits can invalidate message offsets. The failure cases around unbounded minimum values and division by zero must remain aligned with verifier safety rules, not just runtime behavior.

## Test/Build Signals
Successful tests load with the expected log-level output and exact messages such as linked-register propagation, safe-state pruning, and processed-instruction counts. Failure tests must reject with messages like `register with unbounded min value` or `div by zero`. The file's value is strongest when run under the verifier selftest harness with log checking enabled.
