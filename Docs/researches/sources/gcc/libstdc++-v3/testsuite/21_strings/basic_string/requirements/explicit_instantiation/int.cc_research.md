# Research: sources/gcc/libstdc++-v3/testsuite/21_strings/basic_string/requirements/explicit_instantiation/int.cc

## Purpose
This file checks that explicit instantiation of `basic_string` variants is accepted by the library headers.
Relevant standard-mode signals in the file: `c++17`.

## Important APIs/Data Structures
- `std::basic_string`
- `std::char_traits`
- `std::allocator`
- explicit template instantiation declarations

## Control Flow
- The file is compile-only; its main action is a file-scope explicit-instantiation declaration.

## Dependencies
- Header dependencies: `<string>`.

## Integration Points
- DejaGnu directives embedded in comments control the compile/run mode, required language version, and expected warnings or failures for this file.

## Risks
- Compile-only coverage can miss runtime regressions even when overload resolution, diagnostics, or declarations are correct.

## Test/Build Signals
- Active DejaGnu directives: `// { dg-do compile { target c++17_down } }`.
