# Research: sources/linux/tools/testing/selftests/bpf/verifier/dead_code.c

## Purpose
This file tests verifier handling of statically unreachable code and dead branches. It ensures dead instructions do not cause false rejection while still preserving correct validation for live subprogram structure and register liveness.

## Important APIs/Data Structures
The cases use unconditional and conditional jumps, helper call encodings for pseudo subprogram calls, `BPF_FUNC_get_prandom_u32`, `.result`, `.result_unpriv`, `.retval`, and unprivileged rejection messages for subprogram use.

## Control Flow
The tests place unreachable reads, exits, loops, and function bodies at the start, middle, and end of instruction streams. Some programs call subprograms after provably constant branches; others include dead code inside or around function bodies. The final zero-extension case verifies that a dead load does not break the known zero return state.

## Dependencies
The file depends on verifier reachability analysis, constant-branch pruning, subprogram discovery, and unprivileged restrictions for BPF-to-BPF calls.

## Integration Points
It connects control-flow graph pruning with register-state validation. Invalid instructions in dead paths should not poison live verifier state, while subprogram layout still needs coherent validation.

## Risks
The boundary between unreachable code and invalid function layout is subtle. Optimizations that move pruning earlier or later can change diagnostics or whether a dead subprogram is still inspected.

## Test/Build Signals
Most privileged cases accept with fixed return values such as `7`, `1`, `2`, or `0`. Unprivileged subprogram cases reject with the expected message about loading/calling other BPF or kernel functions.
