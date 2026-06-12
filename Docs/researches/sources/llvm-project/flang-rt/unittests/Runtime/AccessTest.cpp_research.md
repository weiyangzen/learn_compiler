# Research: sources/llvm-project/flang-rt/unittests/Runtime/AccessTest.cpp

## Purpose
GoogleTest coverage for the flang runtime `access` extension procedure on POSIX-like systems.

## Important APIs/data structures
Defines `AccessTests`, `AccessType`, `userSkipsPermissionChecks`, `addPIDSuffix`, `exists`, `temp_directory_path`, `createTemporaryFile`, and `callAccess`. The tests call `FORTRAN_PROCEDURE_NAME(access)` with mode strings for read, write, execute, existence, and combinations.

## Control flow
Each test creates or names a temporary file, sets specific owner permission bits with POSIX `open`, calls the Fortran access wrapper with a generated mode string, unlinks the file, and compares the result against expected success or failure. Permission-negative tests account for users such as root that bypass normal checks.

## Dependencies
Depends on `CrashHandlerFixture`, GoogleTest, `flang/Runtime/extensions.h`, and POSIX headers/functions such as `access`, `open`, `unlink`, `geteuid`, and `stat` modes. The whole file is disabled on `_WIN32`.

## Integration points
Included in the `RuntimeTests` gtest binary. It validates the runtime extension entry point visible to lowered Fortran calls.

## Risks
Filesystem permissions vary by platform, mount options, Android temp paths, and test user privileges. Temporary file creation with `O_EXCL` can fail if stale PID-suffixed files remain.

## Test/build signals
Built only for non-Windows targets; failures usually indicate platform permission differences or a regression in the runtime `access` wrapper.
