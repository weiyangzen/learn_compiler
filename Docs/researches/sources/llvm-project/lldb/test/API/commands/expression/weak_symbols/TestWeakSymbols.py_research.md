# Research: sources/llvm-project/lldb/test/API/commands/expression/weak_symbols/TestWeakSymbols.py

## Purpose

Test that we can compile expressions referring to absent weak symbols from a dylib. It belongs to the LLDB API test suite and narrows coverage to the `weak_symbols` fixture without defining production debugger code.

## Important APIs/Data Structures

- Test classes: `TestWeakSymbolsInExpressions(TestBase)`.
- Test/helper methods: `test_weak_symbol_in_expr`, `run_weak_var_check`, `do_test`.
- Decorators and categories: `skipUnlessDarwin`.
- LLDB/test calls used heavily: `self.run_weak_var_check`, `self.frame.EvaluateExpression`, `os.path.join`, `self.getBuildDir`, `skipIf`, `self.build`, `lldb.SBFileSpec`, `self.do_test`, `self.target.FindFirstGlobalVariable`, `value.SetValueFromCString`.
- Assertions/check helpers: `self.assertSuccess`, `self.assertEqual`, `self.assertTrue`.

## Control Flow

- Test flow builds the local fixture with `self.build()` before creating a target or launching the inferior.
- The test stops at a source breakpoint before issuing debugger commands, so expression/frame/memory state is deterministic.
- PExpect-based flow launches an interactive LLDB session and drives terminal input/output directly.

## Dependencies

- Python imports: `os`, `lldb`, `lldbsuite.test.decorators`, `lldbsuite.test.lldbutil`, `lldbsuite.test.lldbtest`.
- Depends on `lldbsuite.test.lldbtest.TestBase`/`PExpectTest` behavior for build directories, command dispatch, and assertions.
- Uses the sibling fixture sources and Makefile in the same test directory when `self.build()` is present.
- Relies on LLDB SB API objects such as `lldb.SBFileSpec` when source breakpoints or targets are created.

## Integration Points

- Representative debugger commands under test: commands are assembled dynamically in the test body.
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
