# Research: sources/gcc/libstdc++-v3/src/c++11/iostream-inst.cc

## Purpose
This file explicitly instantiates `basic_iostream` and the `_Setfill` manipulator wrappers for standard character types. It supplies concrete bidirectional stream class symbols and manipulator helpers.

## Important APIs/Data Structures
The file instantiates `_Setfill<char>`, `setfill(char)`, and `basic_iostream<char>`, plus the `wchar_t` versions when `_GLIBCXX_USE_WCHAR_T` is enabled. No runtime helper functions are implemented beyond those template emissions.

## Control Flow
There is no runtime logic. The translation unit only emits template definitions.

## Dependencies
It includes `<iomanip>` and `<istream>`, which together expose `_Setfill` and `basic_iostream`. Wide-character coverage depends on `_GLIBCXX_USE_WCHAR_T`.

## Integration Points
These symbols are used by streams that combine input and output and by formatting code using `std::setfill`. The instantiations complement the separate `istream` and `ostream` translation units.

## Risks
The risk is mostly missing link symbols if a required manipulator or class template is not instantiated. Because the file is mechanical, behavior bugs would come from the underlying template definitions.

## Test/Build Signals
Linking code that uses `iostream` and `setfill` is the main signal. Separate narrow and wide stream coverage is useful on targets with wide-character support.
