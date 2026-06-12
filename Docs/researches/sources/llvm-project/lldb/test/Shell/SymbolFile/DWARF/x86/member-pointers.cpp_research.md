# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/member-pointers.cpp

## Purpose
This test verifies LLDB prints null member-function pointers with ABI-correct sizes and encodings for GNU/Linux and Windows MSVC targets.

## Important APIs/data structures
The source defines class hierarchies for single, multiple, and virtual inheritance, plus globals `s1`, `s2`, `m1`, `m2`, and `v1` through `v4` of member-function-pointer type.

## Control flow
It compiles a Linux object with DWARF and queries globals directly, then compiles and links a Windows MSVC-style executable and queries the same globals.

## Dependencies
It requires `lld`, `%clangxx`, `%clang_cl`, `lld-link`, `%lldb`, and `FileCheck`.

## Integration points
The test covers LLDB type-system layout for C++ member pointers, target ABI selection, DWARF debug info on ELF and COFF, and variable formatting.

## Risks
Member pointers have ABI-dependent null encodings; a generic implementation can print wrong byte counts or fail for virtual inheritance under MSVC.

## Test/build signals
Expected Linux values are 16-byte zero encodings for all listed member pointers, while MSVC checks include 8-byte single-inheritance nulls and `0xffffffff...` patterns for virtual-inheritance cases.
