# Research: sources/llvm-project/libc/test/integration/src/spawn/test_binary_properties.h

## Purpose
Shares the fixed child file descriptor and expected text between the spawn parent test and child helper binary.

## Important APIs and Data Structures
constants `CHILD_FD`.

## Control Flow
The file is included by neighboring tests and contributes declarations/constants rather than owning a standalone runtime path.

## Dependencies
No textual includes are present; dependencies are expressed by CMake declarations or shared constants.

## Integration Points
Registered through the libc integration CMake hierarchy and run against built libc entrypoints plus real OS, process, thread, or GPU services as applicable.

## Risks
Process tests depend on executable paths, file descriptor inheritance, file actions, and wait-status interpretation.

## Test and Build Signals
Successful compilation into the relevant integration executable and a zero runtime exit status are the primary signals, except for files intentionally modeling expected crashes.
