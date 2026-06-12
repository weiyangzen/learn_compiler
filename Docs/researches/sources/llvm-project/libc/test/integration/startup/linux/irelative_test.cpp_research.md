# Research: sources/llvm-project/libc/test/integration/startup/linux/irelative_test.cpp

## Purpose
Linux startup test for IFUNC resolver handling and IRELATIVE relocation application.

## Important APIs/data structures
Defines implementations `impl_a` and `impl_b`, an `extern "C"` IFUNC resolver, and `my_ifunc` with `__attribute__((ifunc(...)))`.

## Control flow
The resolver selects an implementation, and `TEST_MAIN` calls the IFUNC symbol to assert the relocated function resolves to the expected implementation result.

## Dependencies
Depends on compiler/linker IFUNC support and Linux startup relocation handling.

## Integration points
Validates that libc startup applies indirect relative relocations before user code depends on them.

## Risks
IFUNC support is toolchain- and architecture-sensitive; unsupported targets may fail at compile or link time.

## Test/build signals
Passing requires the IFUNC call to return the expected sentinel value from the selected implementation.
