# Research: sources/llvm-project/lldb/test/API/lang/objc/objc-class-method/TestObjCClassMethod.py

## Purpose
- Test calling functions in class methods.
- LLDB API test module for Objective-C behavior in `objc-class-method`.
- Defines 1 test method(s): `test_without_class_stubs`.

## Important APIs and Data Structures
- `TestObjCClassMethod` derives from `TestBase` and is the main test/helper container.
- Helper methods: `setUp, do_test_with_python_api`.
- Imports: `lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test`.
- Uses LLDB/Python APIs including `lldb.SBFileSpec, GetFrameAtIndex, EvaluateExpression, GetValueAsUnsigned`.
- Assertion surface uses `assertTrue, assertEqual`.

## Control Flow
- `setUp` records source names, breakpoint lines, or executable paths before tests run.
- Tests build the local fixture with the LLDB test harness before creating a target or running commands.
- Execution commonly stops with `lldbutil.run_to_source_breakpoint` at an annotated source comment.

## Dependencies
- Python dependencies are imported LLDB test modules: `lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test`.
- Decorator gates/metadata: `skipUnlessDarwin, add_test_categories(["pyapi"])`.

## Integration Points
- Located in `sources/llvm-project/lldb/test/API/lang/objc/objc-class-method` and discovered by LLDB's API test runner by filename/class naming conventions.
- Each `test_*` method is an entry point for the test runner.
- Integrates with `lldbutil` helpers: `run_to_source_breakpoint`.

## Risks
- Platform/decorator gating means behavior may only be covered on supported hosts or SDKs.
- Objective-C runtime, SDK availability, constant-class behavior, and compiler defaults can affect output strings.

## Test and Build Signals
- File has 51 line(s); generated report is based only on this listed source file.
- Build/test signal: run the LLDB API test for `sources/llvm-project/lldb/test/API/lang/objc/objc-class-method/TestObjCClassMethod.py` and observe 1 test method(s).
- Representative validation APIs: `assertTrue, assertEqual`.
