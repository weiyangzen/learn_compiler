# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-stl/generic/chrono/TestDataFormatterStdChrono.py

## Purpose

`sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-stl/generic/chrono/TestDataFormatterStdChrono.py` is an LLDB API test for standard chrono duration and time point summaries in the `chrono` formatter area. It drives a compiled C++ fixture under LLDB and checks that the data formatter subsystem exposes the expected summaries, synthetic children, pointer/reference behavior, and error handling for the relevant STL type.

## Important APIs and Data Structures

- `class StdChronoDataFormatterTestCase(TestBase)`
- method do_test
- method test_libcxx
- test categories: libc++
- build dictionaries: USE_LIBCPP
- `decorators: add_test_categories(["libc++"]); skipIf(compiler="clang", compiler_version=["<", "17.0"])`

Representative LLDB assertions/commands include:

- frame variable ns
- frame variable us
- frame variable ms
- frame variable s
- frame variable min
- frame variable h
- frame variable d
- frame variable w
- frame variable m
- frame variable y
- 117 additional LLDB command/assertion sites

## Control Flow

The test class builds the fixture, starts or attaches LLDB to the produced executable, stops at source breakpoints, and issues `frame variable`, `expression`, or SB API queries against variables prepared in the companion `main.cpp`. Assertions compare stable substrings, summaries, child values, or expected errors, then category-specific methods repeat the same scenario for libc++, libstdc++, or MSVC STL when present. Key flow helpers are: `lldbutil.run_to_source_breakpoint` locates source comments such as break here or Set break point markers; `lldbutil.continue_to_breakpoint` advances through staged mutations in the C++ fixture.

## Dependencies

- import lldb
- from lldbsuite.test.decorators import *
- from lldbsuite.test.lldbtest import *
- from lldbsuite.test import lldbutil
- paired files: sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-stl/generic/chrono/main.cpp, sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-stl/generic/chrono/Makefile

## Integration Points

This test integrates with the LLDB API test runner, the STL data formatter category under test, and `sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-stl/generic/chrono/main.cpp`, `sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-stl/generic/chrono/Makefile`. Build-category methods select the standard library implementation through the test harness, while cleanup hooks reset custom formatter state so adjacent tests do not inherit local summary, filter, or synthetic-provider changes.

## Risks

- Expected formatter text is intentionally precise; small summary wording changes can fail the test even when the underlying value is reachable.
- The test often has library-specific type spelling and debug-info branches, so typedef names, PDB output, and inline namespace differences are part of the contract.
- Breakpoint comments and fixture variable names are integration points; moving them without updating this test changes the scenario.
- Decorators or runtime skips document known platform/library limitations that should be preserved unless the formatter support changes.

## Test and Build Signals

- Successful signal: the LLDB API test builds the local fixture and all 'self.expect', 'expect_expr', or SB API checks pass for the enabled STL implementation.
- Failure signal: mismatched summaries, missing synthetic children, inability to dereference formatted values, unexpected crashes on invalid states, or unsupported library/runtime combinations.
