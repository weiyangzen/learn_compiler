# Research: sources/llvm-project/libc/test/src/ctype/isxdigit_test.cpp

## Purpose
Verifies default-locale behavior of LIBC_NAMESPACE::isxdigit over representative examples and/or the sampled integer range -255 through 254.

## Important APIs/Data Structures
Uses src/ctype/isxdigit.h and UnitTest expectations. The expected contract is that decimal digits and A-F/a-f classify as hexadecimal digits. It defines local constexpr character arrays and span search helpers to express the accepted set.

## Control Flow
The file runs SimpleTest and DefaultLocale test coverage. The range test iterates integer inputs, applies the local ASCII/default-locale predicate, and expects nonzero classification or exact transformation results from LIBC_NAMESPACE::isxdigit.

## Dependencies
Depends on the libc ctype implementation header for isxdigit, UnitTest, and CPP span for local lookup helpers.

## Integration Points
Registered by ctype/CMakeLists.txt as isxdigit_test under libc-ctype-tests with dependency libc.src.ctype.isxdigit.

## Risks
The tests encode ASCII/default C locale behavior and do not cover locale-sensitive extensions. The sampled negative range checks robustness for non-unsigned-char inputs but does not cover every possible int value.

## Test/Build Signals
Runtime signal is all SimpleTest and DefaultLocale expectations passing for LIBC_NAMESPACE::isxdigit; build signal is successful linkage to libc.src.ctype.isxdigit.
