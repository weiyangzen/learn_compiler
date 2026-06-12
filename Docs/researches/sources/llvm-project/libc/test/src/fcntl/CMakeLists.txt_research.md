# Research: sources/llvm-project/libc/test/src/fcntl/CMakeLists.txt

## Purpose
Registers fcntl-family unit tests and their generated testdata fixture.

## Important APIs/Data Structures
Uses add_custom_target(libc_fcntl_unittests), add_subdirectory(testdata), and add_libc_unittest for creat_test, fcntl_test, and openat_test.

## Control Flow
The suite target is created, testdata generation is attached, then each test executable is declared with source files and libc dependencies such as open, creat, fcntl, openat, close, read, getpid, errno, and fcntl macros.

## Dependencies
Depends on libc fcntl, unistd, errno, hdr fcntl macros, struct_flock, and errno test matchers according to each test's needs.

## Integration Points
Connects file-creation, descriptor, locking, and openat tests to libc_fcntl_unittests.

## Risks
Missing a dependency can fail modular builds even if the source compiles in a monolithic environment. The testdata subdirectory must run for openat_test's generated file.

## Test/Build Signals
Build signal is three linked unit tests under libc_fcntl_unittests plus generated openat.test content.
