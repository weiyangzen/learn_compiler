# Research: sources/llvm-project/lldb/test/API/python_api/symbol-context/two-files/TestSymbolContextTwoFiles.py

## Purpose
- This Python LLDB API test belongs to the requested subset for symbol context lookup across multiple compile units.
- It provides direct LLDB API assertions, a helper provider, build wiring, or an executable/object fixture consumed by adjacent tests.
- Scope note: this report is based only on `sources/llvm-project/lldb/test/API/python_api/symbol-context/two-files/TestSymbolContextTwoFiles.py` from the supplied file list.

## Important APIs/Data Structures
- `SymbolContextTwoFilesTestCase`
- `SymbolContextTwoFilesTestCase.test_lookup_by_address`
- `SymbolContextTwoFilesTestCase.test_ranges_in_multiple_compile_unit`
- `eSymbolContextFunction`
- `eSymbolTypeCode`
- `lldbutil.get_threads_stopped_at_breakpoint`
- `expectedFailureAll(oslist=['windows'])`

## Control Flow
- Test execution is organized around `SymbolContextTwoFilesTestCase`.
- Primary flow enters `SymbolContextTwoFilesTestCase.test_lookup_by_address`, `SymbolContextTwoFilesTestCase.test_ranges_in_multiple_compile_unit` to build targets, launch or attach, stop, inspect LLDB objects, and assert outcomes as applicable.

## Dependencies
- Imports `lldb`, `lldbsuite.test.decorators:*`, `lldbsuite.test.lldbtest:*`, `lldbsuite.test:lldbutil`.
- Relies on the LLDB test harness build step for same-directory fixtures.

## Integration Points
- Integrates with `lldbsuite.test.lldbtest.TestBase` conventions for artifacts, assertions, commands, and teardown.
- Exercises LLDB Python bindings: `eSymbolContextFunction`, `eSymbolTypeCode`.
- Uses `lldbsuite.test.lldbutil` helpers: `get_threads_stopped_at_breakpoint`.

## Risks
- expected-failure annotations can hide platform-specific regressions.
- thread/process timing can affect stop-state checks.

## Test and Build Signals
- Contains 70 lines and 15 assertion/expectation text markers.
- Decorator signals: `expectedFailureAll(oslist=['windows'])`.
- Invokes the test harness build before exercising APIs.
