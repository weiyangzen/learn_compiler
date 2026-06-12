# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_regalloc.c

## Purpose
This file tests verifier register allocation and state tracking around map-value pointers, scalar offsets, spills, and subprogram calls. It checks that safe bounds are preserved and unsafe accesses past a 48-byte map value are rejected.

## Important APIs/Data Structures
The file defines `struct test_val` with `index` and `foo[MAX_ENTRIES]`, plus `map_hash_48b`, a hash map storing that structure. Programs are tracepoint-section naked assembly tests using `bpf_map_lookup_elem`, `bpf_get_prandom_u32`, `BPF_F_ANY_ALIGNMENT`, and static naked subprograms for call cases.

## Control Flow
The cases look up a map value, derive indexes from random values, and perform byte or doubleword accesses into the 48-byte value. Positive tests keep offsets within bounds through masking, source-register marking, spilling, three-register expressions, helper calls, or callee propagation. Negative tests construct offsets at 44 or 48 with sizes that exceed the map value. The final JEQ case walks verifier paths with `r0 == 0` and `r0 == map_value` to ensure spilled map-value handling stays sound.

## Dependencies
The tests depend on verifier map-value bounds checking, scalar-offset range tracking, register liveness through helper calls, spill/fill state, and subprogram call propagation.

## Integration Points
This is a converted verifier tracepoint fixture. It relies on map declaration metadata for value size and on expected messages for invalid map-value offsets.

## Risks
The value-size boundary is central: modifying `struct test_val`, `MAX_ENTRIES`, or access size changes the intended pass/fail split. Random-value masks and spills must remain in the same order to preserve verifier state.

## Test/Build Signals
Successful cases load with `BPF_F_ANY_ALIGNMENT` where annotated. Failure signals include `invalid access to map value, value_size=48 off=48 size=1`, `off=44 size=8`, and `off=48 size=8`.
