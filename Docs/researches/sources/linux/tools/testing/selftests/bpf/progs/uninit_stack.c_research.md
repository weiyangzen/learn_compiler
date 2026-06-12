# Research: sources/linux/tools/testing/selftests/bpf/progs/uninit_stack.c

## Purpose
This verifier test checks stack initialization tracking for fixed offsets, variable offsets, and helper exposure of stack bytes. It is written in naked inline assembly to precisely control stack state.

## Important APIs and Data Structures
The file defines three socket programs: `read_uninit_stack_fixed_off`, `read_uninit_stack_var_off`, and `helper_uninit_to_misc`. `helper_uninit_to_misc` carries `__log_level(7)` and expected log message `fp-104=mmmmmmmm`, making verifier state output part of the test contract.

## Control Flow
The naked programs perform controlled stack writes and reads. The first two read stack slots through fixed and variable offsets. The third uses a helper-facing pattern after a dummy call to verify how uninitialized and miscellaneous stack bytes are represented.

## Dependencies
The source depends on `bpf_misc.h` verifier annotation macros and socket-program verification. Inline assembly must remain compatible with the BPF assembler.

## Integration Points
The verifier selftest runner reads the embedded annotations and compares verifier logs. There is no meaningful runtime packet behavior.

## Risks
Changing instruction order can change verifier stack-state logs. The tests intentionally rely on low-level stack slot classifications.

## Test/Build Signals
Expected signals are successful compilation of naked assembly and verifier logs matching the annotated message.
