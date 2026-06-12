# Research: sources/linux/tools/testing/selftests/x86/thunks.S

## Purpose
Provides a 64-bit assembly thunk that transfers control to 32-bit code for mixed-mode x86 selftests.

## Important APIs/Data Structures
Exports `call32_from_64`, an assembly helper that prepares a far/compat transition according to the local test ABI.

## Control Flow
A 64-bit caller invokes the thunk with a target and arguments; the thunk switches to the expected 32-bit calling context, calls the compat target, and returns control to 64-bit code.

## Dependencies
Depends on x86 segmentation/compat mode mechanics, assembler support, and matching C prototypes in tests that link this object.

## Integration Points
Used by x86 cross-ABI selftests needing controlled calls from 64-bit harnesses into 32-bit test code.

## Risks
Selector values, stack layout, and calling convention mismatches can crash immediately; this file cannot be evaluated independently from its linked harness.

## Test/Build Signals
Build success is the main local signal; runtime validation occurs in the tests that use `call32_from_64`.
