# Research: sources/llvm-project/lldb/test/API/python_api/name_lookup/TestNameLookup.py

## Purpose
- This Python LLDB API test belongs to the requested subset for function name lookup across namespaces and C++ symbols.
- It provides direct LLDB API assertions, a helper provider, build wiring, or an executable/object fixture consumed by adjacent tests.
- Scope note: this report is based only on `sources/llvm-project/lldb/test/API/python_api/name_lookup/TestNameLookup.py` from the supplied file list.

## Important APIs/Data Structures
- `TestNameLookup`
- `TestNameLookup.test_target`
- `eFunctionNameTypeFull`
- `expectedFailureAll(oslist=['windows'], bugnumber='llvm.org/pr21765')`

## Control Flow
- Test execution is organized around `TestNameLookup`.
- Primary flow enters `TestNameLookup.test_target` to build targets, launch or attach, stop, inspect LLDB objects, and assert outcomes as applicable.

## Dependencies
- Imports `lldb`, `lldbsuite.test.decorators:*`, `lldbsuite.test.lldbtest:*`, `lldbsuite.test:lldbutil`.
- Relies on the LLDB test harness build step for same-directory fixtures.

## Integration Points
- Integrates with `lldbsuite.test.lldbtest.TestBase` conventions for artifacts, assertions, commands, and teardown.
- Exercises LLDB Python bindings: `eFunctionNameTypeFull`.

## Risks
- expected-failure annotations can hide platform-specific regressions.

## Test and Build Signals
- Contains 59 lines and 5 assertion/expectation text markers.
- Decorator signals: `expectedFailureAll(oslist=['windows'], bugnumber='llvm.org/pr21765')`.
- Invokes the test harness build before exercising APIs.
