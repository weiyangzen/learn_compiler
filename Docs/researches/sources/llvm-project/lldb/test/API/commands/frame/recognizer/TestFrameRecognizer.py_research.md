# Research: sources/llvm-project/lldb/test/API/commands/frame/recognizer/TestFrameRecognizer.py

## Purpose

Test lldb's frame recognizers. It belongs to the LLDB API test suite and narrows coverage to the `recognizer` fixture without defining production debugger code.

## Important APIs/Data Structures

- Test classes: `FrameRecognizerTestCase(TestBase)`.
- Test/helper methods: `test_frame_recognizer_1`, `test_frame_recognizer_hiding`, `test_frame_recognizer_multi_symbol`, `test_frame_recognizer_target_specific`, `test_frame_recognizer_not_only_first_instruction`, `test_frame_recognizer_disable`, `test_frame_recognizer_delete_invalid_arg`, `test_frame_recognizer_info_invalid_arg`, `test_frame_recognizer_add_invalid_arg`.
- Decorators and categories: `no_debug_info_test`.
- LLDB/test calls used heavily: `self.expect`, `self.runCmd`, `self.assertEqual`, `variables.GetValueAtIndex`, `lldbutil.run_to_name_breakpoint`, `self.build`, `os.path.join`, `self.getSourceDir`, `self.getBuildArtifact`, `frame.GetVariables`.
- Assertions/check helpers: `self.assertEqual`, `self.assertFalse`, `self.assertIn`, `self.assertTrue`.

## Control Flow

- Test flow builds the local fixture with `self.build()` before creating a target or launching the inferior.
- Command output is checked with `self.expect`, including success substrings and expected error paths.

## Dependencies

- Python imports: `lldb`, `lldbsuite.test.decorators`, `lldbsuite.test.lldbtest`, `lldbsuite.test`, `recognizer`.
- Depends on `lldbsuite.test.lldbtest.TestBase`/`PExpectTest` behavior for build directories, command dispatch, and assertions.
- Uses the sibling fixture sources and Makefile in the same test directory when `self.build()` is present.
- Relies on LLDB SB API objects such as `lldb.SBFileSpec` when source breakpoints or targets are created.

## Integration Points

- Representative debugger commands under test: `frame recognizer clear`, `command script import`, `recognizer.py`, `frame recognizer list`, `no matching results found.`, `frame recognizer add -l recognizer.MyFrameRecognizer -s a.out -n foo`, `0: recognizer.MyFrameRecognizer, module a.out, demangled symbol foo`, `frame recognizer add -l recognizer.MyOtherFrameRecognizer -s a.out -n bar -x`, `1: recognizer.MyOtherFrameRecognizer, module a.out, demangled symbol regex bar`, `frame recognizer delete 0`.
- Integrated with the LLDB API test runner, which discovers `TestBase` subclasses and invokes methods named `test*`.
- Build artifacts are resolved through harness helpers such as `getBuildArtifact`, `createTestTarget`, or `run_to_source_breakpoint` when present.

## Risks

- String-matched command output can become brittle if LLDB wording changes while behavior remains correct.
- Expression and frame tests depend on precise stop locations and variable availability in debug info.
- Decorator-gated tests may silently skip on unsupported architectures, OSes, remote configurations, or missing optional runtime support.
- Command-driven tests are sensitive to target setup ordering and to stale debugger state between tests.

## Test and Build Signals

- A passing signal is successful discovery and execution by the LLDB API test runner.
- Build signal: `self.build()` completes for the sibling fixture when the test needs an inferior.
- Runtime signal: every `expect`, `expect_expr`, or assertion observes the requested result values, substrings, errors, or child values.
- Skip/xfail decorators are part of the expected signal on unsupported targets and should be preserved when interpreting results.
