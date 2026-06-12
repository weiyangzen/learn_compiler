# Research: sources/llvm-project/libc/test/src/ctype/CMakeLists.txt

## Purpose
Registers the libc ctype test suite and one test target per ctype classifier or transformer in this subset.

## Important APIs/Data Structures
Uses add_custom_target(libc-ctype-tests) and add_libc_test blocks for isalnum, isalpha, isascii, isblank, iscntrl, isdigit, isgraph, islower, isprint, ispunct, isspace, isupper, isxdigit, toascii, tolower, and toupper.

## Control Flow
CMake declares the suite target, then each add_libc_test names the test source and the matching libc.src.ctype dependency.

## Dependencies
Depends on the corresponding libc.src.ctype implementation target for each test file. The individual sources add UnitTest and any local span helpers they need.

## Integration Points
Central build entry for default-locale ctype coverage under libc-ctype-tests.

## Risks
The CMake file only wires tests; it does not express shared helper dependencies for files that include CPP span, so those are expected to arrive through target dependency propagation or broader test infrastructure.

## Test/Build Signals
Build signal is all sixteen ctype tests registered and linked into the libc-ctype-tests suite.
