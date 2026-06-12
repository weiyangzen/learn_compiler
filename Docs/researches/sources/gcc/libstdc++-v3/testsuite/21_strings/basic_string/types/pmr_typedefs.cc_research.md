# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string/types/pmr_typedefs.cc

## Purpose
This file checks required type aliases and ABI-facing type properties for `basic_string`.
Relevant standard-mode signals in the file: `c++17`.

## Important APIs/Data Structures
- `std::basic_string`
- `std::pmr::string`
- `std::pmr::wstring`
- `std::char_traits`
- compile-time `static_assert` checks

## Control Flow
- The file is mostly declaration-driven: it relies on file-scope `static_assert` expressions instead of a runtime driver.
- Success is encoded entirely in constant evaluation and compilation; there is no runtime oracle.

## Dependencies
- Header dependencies: `<string>`.

## Integration Points
- DejaGnu directives embedded in comments control the compile/run mode, required language version, and expected warnings or failures for this file.

## Risks
- Compile-only coverage can miss runtime regressions even when overload resolution, diagnostics, or declarations are correct.

## Test/Build Signals
- Active DejaGnu directives: `// { dg-do compile { target c++17 } }`; `// { dg-require-effective-target cxx11_abi }`.
- Primary pass condition is successful constant evaluation and compilation.
