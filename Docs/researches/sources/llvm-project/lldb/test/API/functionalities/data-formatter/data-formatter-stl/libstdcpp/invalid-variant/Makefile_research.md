# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-stl/libstdcpp/invalid-variant/Makefile

## Purpose

`sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-stl/libstdcpp/invalid-variant/Makefile` is the LLDB API test build fragment for the invalid libstdc++ variant state handling formatter scenario. It tells the test make system which fixture source to compile and which language or compiler options are required before the Python formatter assertions run.

## Important APIs and Data Structures

- `CXX_SOURCES := main.cpp`
- `CXXFLAGS_EXTRAS := -std=c++17`
- `USE_LIBSTDCPP := 1`
- include Makefile.rules

## Control Flow

The make fragment declares the fixture sources and any extra compiler settings, then delegates the actual build recipe to `Makefile.rules`. LLDB test infrastructure supplies category-specific variables such as libc++, libstdc++, MSVC STL, or C++ standard selection when a Python test requests them.

## Dependencies

- `local assignment 'CXX_SOURCES := main.cpp'`
- `local assignment 'CXXFLAGS_EXTRAS := -std=c++17'`
- `local assignment 'USE_LIBSTDCPP := 1'`
- included make rules 'Makefile.rules'
- paired files: sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-stl/libstdcpp/invalid-variant/TestDataFormatterInvalidStdVariant.py, sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-stl/libstdcpp/invalid-variant/main.cpp

## Integration Points

This file is consumed by the LLDB test harness when `sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-stl/libstdcpp/invalid-variant/TestDataFormatterInvalidStdVariant.py`, `sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-stl/libstdcpp/invalid-variant/main.cpp` requests a build. It bridges Python test categories and the actual C++ fixture executable, preserving debug-info generation and standard-library selection through the shared make rules.

## Risks

- Incorrect source lists or missing C++ standard flags can make the Python test fail before any formatter assertion runs.
- 'Makefile.rules' is the integration boundary; local variables must use names the LLDB test make system recognizes.
- Tests for newer library types may require C++20 or coroutine/ranges support, so removing extra flags can silently disable the intended scenario.

## Test and Build Signals

- Build signal: invoking the LLDB API test for this directory compiles the declared 'CXX_SOURCES' without missing headers or unsupported language-mode errors.
- Integration signal: the resulting executable has the debug info and source mapping needed for the paired Python test to set breakpoints in 'main.cpp'.
