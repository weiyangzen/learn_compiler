# Research: sources/linux/tools/testing/selftests/x86/thunks_32.S

## Purpose
Provides a 32-bit assembly thunk that transfers control to 64-bit code for mixed-mode x86 selftests.

## Important APIs/Data Structures
Exports `call64_from_32`, an assembly entry point matching the companion mixed-mode calling convention.

## Control Flow
A 32-bit caller enters the thunk, which arranges the long-mode transition/call frame, calls the 64-bit target, and returns to the compat caller when the target completes.

## Dependencies
Depends on x86 mixed-mode support, valid selectors, assembler/object format support, and paired harness code.

## Integration Points
Complements `thunks.S` for tests that need bidirectional 32/64-bit execution transitions.

## Risks
Mode-switch details are unforgiving; stack or selector mistakes lead to faults rather than clean test failures.

## Test/Build Signals
The object must assemble for 32-bit builds; runtime success is reported by linked cross-ABI tests.
