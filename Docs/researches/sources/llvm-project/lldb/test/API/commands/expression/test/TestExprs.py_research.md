# Research: sources/llvm-project/lldb/test/API/commands/expression/test/TestExprs.py

## Purpose

Test many basic expression commands and SBFrame.EvaluateExpression() API.  Test cases:  o test_many_expr_commands:   Test many basic expression commands. o test_evaluate_expression_python:   Use Python APIs (SBFrame.EvaluateExpression()) to evaluate expressions. o test_expr_commands_can_handle_quotes:   Throw some expression commands with quotes at lldb. It belongs to the LLDB API test suite and narrows coverage to the `test` fixture without defining production debugger code.

## Important APIs/Data Structures

- Test classes: `BasicExprCommandsTestCase(TestBase)`.
- Test/helper methods: `setUp`, `build_and_run`, `test_floating_point_expr_commands`, `test_many_expr_commands`, `test_evaluate_expression_python`, `test_expr_commands_can_handle_quotes`.
- Decorators and categories: `skipIfWasm`, `unittest.expectedFailure`, `expectedFlakeyNetBSD`.
- LLDB/test calls used heavily: `self.expect`, `self.expect_expr`, `self.runCmd`, `frame.EvaluateExpression`, `self.DebugSBValue`, `val.GetValue`, `self.assertEqual`, `self.build`, `lldbutil.run_break_set_by_file_and_line`, `self.build_and_run`.
- Assertions/check helpers: `self.assertTrue`, `self.assertIsNotNone`, `self.assertEqual`, `self.assertGreater`.

## Control Flow

- `setUp` prepares shared build artifacts, source locations, or command state before individual test methods run.
- Test flow builds the local fixture with `self.build()` before creating a target or launching the inferior.
- The test stops at a source breakpoint before issuing debugger commands, so expression/frame/memory state is deterministic.
- Assertions use `expect_expr` to evaluate expressions and compare result type, value, or children.
- Command output is checked with `self.expect`, including success substrings and expected error paths.

## Dependencies

- Python imports: `unittest`, `lldb`, `lldbsuite.test.decorators`, `lldbsuite.test.lldbtest`, `lldbsuite.test`.
- Depends on `lldbsuite.test.lldbtest.TestBase`/`PExpectTest` behavior for build directories, command dispatch, and assertions.
- Uses the sibling fixture sources and Makefile in the same test directory when `self.build()` is present.
- Relies on LLDB SB API objects such as `lldb.SBFileSpec` when source breakpoints or targets are created.

## Integration Points

- Representative debugger commands under test: `settings set auto-confirm true`, `file`, `a.out`, `run`, `expression 2.234f`, `\(float\) \$.* = 2\.234`, `2`, `int`, `2ull`, `unsigned long long`.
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
