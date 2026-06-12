# Research: sources/llvm-project/libc/test/src/link/dl_iterate_phdr_test.cpp

## Purpose
Tests basic callback and return-value behavior of dl_iterate_phdr.

## Important APIs/Data Structures
Defines callbacks save_return_1 and save_return_0 that store info->dlpi_phnum through the arg pointer and return 1 or 0. Uses LIBC_NAMESPACE::dl_iterate_phdr and struct dl_phdr_info.

## Control Flow
OnlyExecutable expects iteration to stop and return 1 when the callback returns 1. BothExecutableAndVDSO expects return 0 when the callback returns 0. Both verify a positive program header count was observed.

## Dependencies
Depends on hdr/types/size_t.h, src/link/dl_iterate_phdr.h, and UnitTest.

## Integration Points
Registered by link/CMakeLists.txt in libc_link_unittests.

## Risks
The test assumes at least the executable has program headers. It does not validate each module, ordering, names, or VDSO-specific details despite the second test name.

## Test/Build Signals
Runtime signal is dl_iterate_phdr returning the callback's nonzero stop value or zero completion value and writing a positive dlpi_phnum.
