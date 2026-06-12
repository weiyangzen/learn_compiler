# Research: sources/llvm-project/libcxx/test/libcxx/utilities/any/size_and_alignment.pass.cpp

## Purpose
Locks libc++'s expected `std::any` object size and alignment.

## Important APIs/Data Structures
`std::any`, `sizeof`, `alignof`, and pointer size/alignment assumptions.

## Control Flow
`main` performs two static assertions: `sizeof(std::any) == sizeof(void*) * 4` and alignment equals pointer alignment.

## Dependencies
Includes `<any>` and `test_macros.h`; unsupported before C++17.

## Integration Points
Acts as an ABI/layout regression test for `std::any`.

## Risks
Any ABI change to `std::any` storage layout will fail this test and requires deliberate handling.

## Test/Build Signals
Compile success means `std::any` layout matches libc++'s expected ABI.
