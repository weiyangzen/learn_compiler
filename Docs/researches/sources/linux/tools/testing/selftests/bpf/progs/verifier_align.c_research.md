# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_align.c

## Purpose
This verifier test checks alignment and variable-offset tracking for scalar and packet-pointer arithmetic. It asserts precise verifier log states for shifts, additions, multiplications, packet offsets, subtraction, and dubious pointer arithmetic.

## Important APIs and Data Structures
The file contains naked TC programs such as `mov`, `shift`, `addsub`, `mul`, `unknown_shift`, `unknown_mul`, `packet_const_offset`, `packet_variable_offset`, `packet_variable_offset_2`, `dubious_pointer_arithmetic`, `variable_subtraction`, and `pointer_variable_subtraction`. Macros prepare packet pointers and unknown scalar values. Embedded `__msg` annotations are central test data.

## Control Flow
Most programs execute inline assembly that creates known or partially-known scalar values, combines them with packet pointers, and performs bounds checks. Positive cases verify expected verifier state; the negative dubious-pointer case expects rejection for an impossible packet offset.

## Dependencies
The file depends on TC program verification, `bpf_misc.h` annotations, and BPF assembler support for naked inline assembly.

## Integration Points
The verifier selftest runner loads each section and checks log output against the annotated register-state messages.

## Risks
These tests are intentionally coupled to verifier logging. Log formatting, instruction numbering, or tnum precision changes can affect expected messages.

## Test/Build Signals
Expected signals are verifier success for positive alignment cases, verifier failure for the annotated negative case, and matching log messages.
