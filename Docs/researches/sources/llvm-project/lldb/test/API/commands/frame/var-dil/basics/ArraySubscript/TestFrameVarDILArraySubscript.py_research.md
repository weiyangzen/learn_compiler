# Research: sources/llvm-project/lldb/test/API/commands/frame/var-dil/basics/ArraySubscript/TestFrameVarDILArraySubscript.py

## Purpose

Test DIL array subscript. It belongs to the LLDB API test suite and narrows coverage to the `ArraySubscript` fixture without defining production debugger code.

## Important APIs/Data Structures

- Test classes: `TestFrameVarDILArraySubscript(TestBase)`.
- Test/helper methods: `test_subscript`, `test_subscript_synthetic`.
- Decorators and categories: none found.
- LLDB/test calls used heavily: `self.expect_var_path`, `self.expect`, `self.runCmd`, `self.build`, `lldbutil.run_to_source_breakpoint`, `frame.GetValueForVariablePath`, `lldb.SBFileSpec`, `thread.GetFrameAtIndex`, `self.assertFailure`, `self.assertSuccess`.
- Assertions/check helpers: `self.assertFailure`, `self.assertSuccess`.

## Control Flow

- Test flow builds the local fixture with `self.build()` before creating a target or launching the inferior.
- The test stops at a source breakpoint before issuing debugger commands, so expression/frame/memory state is deterministic.
- Command output is checked with `self.expect`, including success substrings and expected error paths.

## Dependencies

- Python imports: `lldb`, `lldbsuite.test.lldbtest`, `lldbsuite.test.decorators`, `lldbsuite.test`.
- Depends on `lldbsuite.test.lldbtest.TestBase`/`PExpectTest` behavior for build directories, command dispatch, and assertions.
- Uses the sibling fixture sources and Makefile in the same test directory when `self.build()` is present.
- Relies on LLDB SB API objects such as `lldb.SBFileSpec` when source breakpoints or targets are created.

## Integration Points

- Representative debugger commands under test: `settings set target.experimental.use-DIL true`, `frame var 'int_arr[1.0]'`, `array subscript is not an integer`, `frame var 'idx_1_ref[0]'`, `bitfield range 0:0 is not valid`, `frame var 'int_arr[int_ptr]'`, `frame var 'p_void[0]'`, `subscript of pointer to incomplete type 'void'`, `script from myArraySynthProvider import *`, `type synth add -l myArraySynthProvider myArray`.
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
