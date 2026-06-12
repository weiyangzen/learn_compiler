# Research: sources/llvm-project/lldb/test/API/lang/objc/objc-static-method-stripped/TestObjCStaticMethodStripped.py

## Purpose
- Test calling functions in static methods with a stripped binary.
- LLDB API test module for Objective-C behavior in `objc-static-method-stripped`.
- Defines 1 test method(s): `test_with_python_api`.

## Important APIs and Data Structures
- `TestObjCStaticMethodStripped` derives from `TestBase` and is the main test/helper container.
- Helper methods: `setUp`.
- Imports: `lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test`.
- Uses LLDB/Python APIs including `CreateTarget, BreakpointCreateByLocation, GetFrameAtIndex, EvaluateExpression, GetSummary, GetValueAsUnsigned`.
- Assertion surface uses `assertTrue, assertNotEqual, assertEqual`.

## Control Flow
- `setUp` records source names, breakpoint lines, or executable paths before tests run.
- Tests build the local fixture with the LLDB test harness before creating a target or running commands.
- The test creates explicit breakpoints and validates stop state or hit locations.

## Dependencies
- Python dependencies are imported LLDB test modules: `lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test`.
- Decorator gates/metadata: `add_test_categories(["pyapi"]), skipIf(`.

## Integration Points
- Located in `sources/llvm-project/lldb/test/API/lang/objc/objc-static-method-stripped` and discovered by LLDB's API test runner by filename/class naming conventions.
- Each `test_*` method is an entry point for the test runner.
- Integrates with `lldbutil` helpers: `get_threads_stopped_at_breakpoint`.

## Risks
- Platform/decorator gating means behavior may only be covered on supported hosts or SDKs.
- Objective-C runtime, SDK availability, constant-class behavior, and compiler defaults can affect output strings.

## Test and Build Signals
- File has 72 line(s); generated report is based only on this listed source file.
- Build/test signal: run the LLDB API test for `sources/llvm-project/lldb/test/API/lang/objc/objc-static-method-stripped/TestObjCStaticMethodStripped.py` and observe 1 test method(s).
- Breakpoint line discovery uses `line_number(...)`, so source comments are part of the test contract.
- Representative validation APIs: `assertTrue, assertNotEqual, assertEqual`.
