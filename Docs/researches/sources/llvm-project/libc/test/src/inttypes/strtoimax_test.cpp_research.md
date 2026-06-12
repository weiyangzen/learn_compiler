# Research: sources/llvm-project/libc/test/src/inttypes/strtoimax_test.cpp

## Purpose
Binds the shared strtol-style conversion tests to strtoimax.

## Important APIs/Data Structures
Uses STRTOL_TEST(Strtoimax, LIBC_NAMESPACE::strtoimax) from test/src/stdlib/StrtolTest.h.

## Control Flow
The file includes the strtoimax implementation header and expands the macro to generate conversion test cases.

## Dependencies
Depends on src/inttypes/strtoimax.h, UnitTest, and stdlib StrtolTest support.

## Integration Points
Registered by inttypes/CMakeLists.txt in libc_inttypes_tests.

## Risks
Test behavior is controlled by the shared macro, so this file mainly risks stale binding if the function signature or macro contract changes.

## Test/Build Signals
Build signal is macro expansion and linking against libc.src.inttypes.strtoimax; runtime signal is the shared strtol tests passing.
