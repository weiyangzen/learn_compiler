# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-override-cxx26.cpp

## Purpose
This test checks `modernize-use-override` with C++26 deleted function syntax carrying a reason string.

## Important APIs/Data Structures
`Base::f` and `Derived::f` are virtual functions declared as `= delete("")`.

## Control Flow
The C++26-or-later run includes `modernize-use-override` and `cppcoreguidelines-explicit-virtual-functions`. The derived function should lose `virtual` and gain `override` before the deleted definition.

## Dependencies
It depends on C++26 parser support for reasoned delete syntax and override matching.

## Integration Points
The file validates fix-it placement relative to `= delete("...")`.

## Risks
The risk is inserting `override` after the deleted specifier or dropping the reason string, producing invalid C++26 code.

## Test/Build Signals
Passing requires the fix `void f() override = delete("");`.
