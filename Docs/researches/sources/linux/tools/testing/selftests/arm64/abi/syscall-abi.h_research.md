# Research: sources/linux/tools/testing/selftests/arm64/abi/syscall-abi.h

## Purpose
This header shares SVCR bit definitions between the C and assembly portions of the syscall ABI test.

## Important APIs/Data Structures
It defines `SVCR_ZA_MASK`, `SVCR_SM_MASK`, `SVCR_ZA_SHIFT`, and `SVCR_SM_SHIFT`.

## Control Flow
There is no runtime control flow.

## Dependencies
The header has no external includes and is safe for both C and assembly inclusion.

## Integration Points
`syscall-abi.c` uses the masks in setup/check logic, while `syscall-abi-asm.S` uses the shifts to test and manipulate SME streaming/ZA state.

## Risks
Incorrect bit definitions would invalidate both setup and validation, causing the test to agree with itself while not matching architectural SVCR layout.

## Test/Build Signals
Build failures would indicate incompatible inclusion in C or assembly. Runtime mismatches in SME tests may point back to these constants.
