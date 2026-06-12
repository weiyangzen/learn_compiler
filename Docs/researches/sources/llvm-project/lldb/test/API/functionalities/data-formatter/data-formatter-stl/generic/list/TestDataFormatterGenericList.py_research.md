# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-stl/generic/list/TestDataFormatterGenericList.py

## Purpose

`sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-stl/generic/list/TestDataFormatterGenericList.py` is an LLDB API test for generic std::list synthetic children and loop protection in the `list` formatter area. It drives a compiled C++ fixture under LLDB and checks that the data formatter subsystem exposes the expected summaries, synthetic children, pointer/reference behavior, and error handling for the relevant STL type.

## Important APIs and Data Structures

- `class GenericListDataFormatterTestCase(TestBase)`
- method setUp
- method do_test_with_run_command
- method cleanup
- method do_test_ptr_and_ref
- method test_with_run_command_libstdcpp
- method test_ptr_and_ref_libstdcpp
- method test_with_run_command_libcpp
- method test_ptr_and_ref_libcpp
- method test_with_run_command_msvcstl
- method test_ptr_and_ref_msvcstl
- test categories: libc++, libstdcxx, msvcstl
- build dictionaries: USE_LIBCPP, USE_LIBSTDCPP
- `decorators: add_test_categories(["libc++"]); add_test_categories(["libstdcxx"]); add_test_categories(["msvcstl"])`

Representative LLDB assertions/commands include:

- thread list
- frame variable numbers_list --raw
- frame variable &numbers_list._M_impl._M_node --raw
- frame variable numbers_list
- expression numbers_list
- frame variable numbers_list
- frame variable numbers_list
- frame variable numbers_list
- expression numbers_list
- frame variable numbers_list[0]
- 37 additional LLDB command/assertion sites

## Control Flow

The test class builds the fixture, starts or attaches LLDB to the produced executable, stops at source breakpoints, and issues `frame variable`, `expression`, or SB API queries against variables prepared in the companion `main.cpp`. Assertions compare stable substrings, summaries, child values, or expected errors, then category-specific methods repeat the same scenario for libc++, libstdc++, or MSVC STL when present. Key flow helpers are: `lldbutil.run_to_source_breakpoint` locates source comments such as break here or Set break point markers; `lldbutil.continue_to_breakpoint` advances through staged mutations in the C++ fixture; tear-down cleanup clears type formats, summaries, filters, and synthetic providers.

## Dependencies

- import lldb
- from lldbsuite.test.decorators import *
- from lldbsuite.test.lldbtest import *
- from lldbsuite.test import lldbutil
- paired files: sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-stl/generic/list/main.cpp, sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-stl/generic/list/Makefile

## Integration Points

This test integrates with the LLDB API test runner, the STL data formatter category under test, and `sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-stl/generic/list/main.cpp`, `sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-stl/generic/list/Makefile`. Build-category methods select the standard library implementation through the test harness, while cleanup hooks reset custom formatter state so adjacent tests do not inherit local summary, filter, or synthetic-provider changes.

## Risks

- Expected formatter text is intentionally precise; small summary wording changes can fail the test even when the underlying value is reachable.
- The test often has library-specific type spelling and debug-info branches, so typedef names, PDB output, and inline namespace differences are part of the contract.
- Breakpoint comments and fixture variable names are integration points; moving them without updating this test changes the scenario.

## Test and Build Signals

- Successful signal: the LLDB API test builds the local fixture and all 'self.expect', 'expect_expr', or SB API checks pass for the enabled STL implementation.
- Failure signal: mismatched summaries, missing synthetic children, inability to dereference formatted values, unexpected crashes on invalid states, or unsupported library/runtime combinations.
