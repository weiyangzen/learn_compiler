# Research: sources/linux/tools/testing/selftests/kvm/x86/fastops_test.c

## Purpose
Compares native execution and forced-emulation execution for many x86 fastop instructions across byte, word, dword, and qword operands.

## Important APIs/Data Structures
Uses macros that wrap inline assembly with and without `KVM_FEP`, flag capture through `pushfq`, safe exception wrappers for division, and the `vals[]` operand matrix.

## Control Flow
Guest code calls `guest_test_fastops()` for four integer widths. For each operand combination it executes one-operand, two-operand, CL-shift, and divide instructions natively and under forced emulation, then compares output values, flags, and exceptions. `main()` requires forced emulation support, runs one vCPU, and expects completion.

## Dependencies
Requires `is_forced_emulation_enabled`, x86 selftest processor helpers, and compiler support for the inline assembly constraints.

## Integration Points
Exercises KVM's fast instruction emulator for arithmetic, logic, bit-test, shifts/rotates, multiply, compare/test, and divide paths.

## Risks
Inline assembly macro complexity is high; any compiler constraint issue can create false failures. Undefined architectural flags are avoided only where handled by paired native/emulated comparison.

## Test/Build Signals
Passes when every forced-emulated fastop matches native behavior and the guest reports `UCALL_DONE`.
