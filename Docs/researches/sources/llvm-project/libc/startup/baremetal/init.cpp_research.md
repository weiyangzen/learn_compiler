# Research: sources/llvm-project/libc/startup/baremetal/init.cpp

## Purpose
Provides startup runtime implementation for `sources/llvm-project/libc/startup/baremetal/init.cpp`, participating in process or image entry before user `main` runs.

## Important APIs/Data Structures
Primary callable(s): `void __libc_init_array(void)`.

## Control Flow
Iterates linker-provided constructor or destructor arrays in the required order and calls each function pointer.

## Dependencies
Includes: `startup/baremetal/init.h`, `src/__support/macros/config.h`, `stddef.h`.

## Integration Points
Called from baremetal start files; declarations are in adjacent headers.

## Risks
Array boundary symbols and call order must match linker script conventions.

## Test/Build Signals
Baremetal constructor/destructor smoke tests are the main validation.
