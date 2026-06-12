# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_linked_scalars.c

## Purpose
This verifier selftest stresses how the BPF verifier tracks scalar identity, linked scalar ranges, precision, and pruning after arithmetic. The programs are socket-section verifier fixtures, mostly in naked inline BPF assembly, that intentionally construct equivalent scalar values, diverging scalar IDs, division/modulo edge cases, and pointer-offset expressions.

## Important APIs/Data Structures
The file uses `SEC("socket")`, `__success`, `__failure`, `__msg`, `__description`, `__naked`, and immediate relocation helpers from `bpf_misc.h`. It calls `bpf_get_prandom_u32` to create unknown scalar input and uses iterator kfuncs `bpf_iter_num_new`, `bpf_iter_num_next`, and `bpf_iter_num_destroy` in the `spurious_precision_marks` path. There are no persistent maps; the relevant data is verifier register state, stack slots, scalar IDs, and frame-pointer-relative offsets.

## Control Flow
Each test is a standalone BPF program. Early cases derive two or more scalars from the same random value and then use shifts, masks, adds, subtracts, divisions, and modulo operations to check whether verifier range information remains linked. Several tests deliberately reach `div by zero` diagnostics after the verifier should prove a divisor may be zero. Later tests mix ALU32 negative offsets, iterator state on the stack, and inconsistent `base_id` pruning after `add_const`.

## Dependencies
The source depends on kernel selftest BPF headers, inline assembly constraints, and verifier-test macros from `bpf_misc.h`. Runtime behavior depends on verifier scalar-range logic, precision marking, kfunc iterator modeling, and helper call clobber rules.

## Integration Points
The file is consumed by the libbpf-based verifier selftest harness under `tools/testing/selftests/bpf`. Expected verifier decisions are encoded in annotations rather than C assertions. It integrates with the generic socket program type and with verifier log matching through `__msg`.

## Risks
The tests are sensitive to verifier wording and to harmless-looking scalar-state changes. Optimizing or simplifying the assembly can remove the exact linked-scalar relationships being tested. Iterator kfunc availability and CPU/JIT support can also affect build coverage.

## Test/Build Signals
Passing signals are object build success and verifier outcomes matching `__success` or `__failure` annotations. Important negative signals include `math between fp pointer and 2147483647 is not allowed`, `div by zero`, and `invalid variable-offset` for the pruning regression.
