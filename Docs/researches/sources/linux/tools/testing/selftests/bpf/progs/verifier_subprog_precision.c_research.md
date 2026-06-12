# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_subprog_precision.c

## Purpose
This file tests precise scalar tracking across BPF subprogram calls, callback frames, callee-saved registers, global functions, callback return constraints, and exception/callback control-flow edges. It ensures precision backtracking crosses frame boundaries only as needed and records correct verifier log paths.

## Important APIs/Data Structures
It defines `vals[]` in `.data.vals` and several naked subprograms such as `identity_subprog`, `callback_subprog`, `fp_leaking_subprog`, `sneaky_fp_leaking_subprog`, and callback helpers. Programs use `SEC("?raw_tp")`, `__log_level(2)`, extensive `__msg` assertions, and helpers such as `bpf_loop` and `bpf_get_prandom_u32`. The central data structures are verifier frames, parent states, callback frames, and stack/register precision marks.

## Control Flow
Main programs create scalar indexes, call subprograms, multiply or mask values, and use them in pointer arithmetic against global data to force precision. Some subprograms return normal scalars, while others return frame-pointer-derived values to test that stack pointers do not pollute precision. Callback tests invoke `bpf_loop`, propagate callback return values, and verify both accepted and rejected callback return ranges. Later tests stress callee-saved registers in parent frames, global subprograms, callbacks, and paths where precision must be marked through caller and callee state.

## Dependencies
The file depends on `<errno.h>`, `<string.h>`, `<linux/bpf.h>`, `<bpf/bpf_helpers.h>`, `bpf_misc.h`, and kernel filter definitions. It depends strongly on verifier log wording for `mark_precise`, frame numbers, parent state, and helper call names.

## Integration Points
It integrates with verifier subprogram analysis, global function handling, callback verification for `bpf_loop`, callee-saved register propagation, and precise scalar backtracking. The `?raw_tp` section form lets the harness autoload raw tracepoint-style programs while tolerating optional attach behavior.

## Risks
This is a high-brittleness log-based test file: instruction indexes, frame numbers, and precision-walk text can shift after verifier refactors. The callback return failure case protects a verifier contract that callback `R0` must be in `[0, 1]`; weakening it would be security-relevant.

## Test/Build Signals
Passing signals are successful loads with expected `mark_precise` logs across frame 0, frame 1, and callback frames, plus one intentional callback-return failure with an out-of-range `R0` diagnostic. The file should be run with verifier log level high enough for all `__msg` checks.
