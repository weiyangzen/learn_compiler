# Research: sources/llvm-project/lldb/test/API/lang/objc/objc-new-syntax/TestObjCNewSyntaxLiteral.py

## Purpose
- Test that the Objective-C syntax for dictionary/array literals and indexing works
- LLDB API test module for Objective-C behavior in `objc-new-syntax`.
- Defines 4 test method(s): `test_char_literal, test_integer_literals, test_float_literal, test_expressions_in_literals`.

## Important APIs and Data Structures
- `ObjCNewSyntaxTestCaseLiteral` derives from `ObjCNewSyntaxTest` and is the main test/helper container.
- Imports: `lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test, ObjCNewSyntaxTest`.

## Control Flow
- Debugger command checks include `expr --object-description -- @'a'` plus 9 more command expectation(s).

## Dependencies
- Python dependencies are imported LLDB test modules: `lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test, ObjCNewSyntaxTest`.
- Decorator gates/metadata: `skipIf(macos_version=["<", "10.12"]), expectedFailureAll(archs=["i[3-6]86"])`.

## Integration Points
- Located in `sources/llvm-project/lldb/test/API/lang/objc/objc-new-syntax` and discovered by LLDB's API test runner by filename/class naming conventions.
- Each `test_*` method is an entry point for the test runner.
- Exercises the command interpreter through `self.expect`/`self.runCmd` as well as SB API calls.

## Risks
- Platform/decorator gating means behavior may only be covered on supported hosts or SDKs.
- Objective-C runtime, SDK availability, constant-class behavior, and compiler defaults can affect output strings.
- String and regex expectations are sensitive to LLDB formatting changes.

## Test and Build Signals
- File has 88 line(s); generated report is based only on this listed source file.
- Build/test signal: run the LLDB API test for `sources/llvm-project/lldb/test/API/lang/objc/objc-new-syntax/TestObjCNewSyntaxLiteral.py` and observe 4 test method(s).
- Representative command expectation: `expr --object-description -- @'a'`.
