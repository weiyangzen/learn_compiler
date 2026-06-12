# Research: sources/llvm-project/libc/test/integration/startup/linux/irelative_no_ifunc_test.cpp

## Purpose
Linux startup regression test for including IRELATIVE relocation support without requiring an actual IFUNC in the test binary.

## Important APIs/data structures
Includes `startup/linux/irelative.h` and integration assertions.

## Control flow
The file primarily verifies that startup IRELATIVE support can be referenced and linked in a no-IFUNC scenario.

## Dependencies
Depends on Linux startup relocation headers and integration test infrastructure.

## Integration points
Guards the boundary between startup relocation support and test binaries that do not define IFUNC resolvers.

## Risks
This is more of a build/link sentinel than a behavioral test, so runtime assertions are limited.

## Test/build signals
Successful compilation/linking and normal test process exit are the key signals.
