# Research: sources/llvm-project/lldb/test/API/commands/expression/persistent_variables/TestPersistentVariables.py

## Purpose

Test that lldb persistent variables works correctly. It belongs to the LLDB API test suite and narrows coverage to the `persistent_variables` fixture without defining production debugger code.

## Important APIs/Data Structures

- Test classes: `PersistentVariablesTestCase(TestBase)`.
- Test/helper methods: `test_persistent_variables`.
- Decorators and categories: none found.
- LLDB/test calls used heavily: `self.expect_expr`, `self.expect`, `self.build`, `lldbutil.run_to_source_breakpoint`, `self.runCmd`, `lldb.SBFileSpec`.
- Assertions/check helpers: command expectations via TestBase helpers.

## Control Flow

- Test flow builds the local fixture with `self.build()` before creating a target or launching the inferior.
- The test stops at a source breakpoint before issuing debugger commands, so expression/frame/memory state is deterministic.
- Assertions use `expect_expr` to evaluate expressions and compare result type, value, or children.
- Command output is checked with `self.expect`, including success substrings and expected error paths.

## Dependencies

- Python imports: `lldb`, `lldbsuite.test.lldbtest`.
- Depends on `lldbsuite.test.lldbtest.TestBase`/`PExpectTest` behavior for build directories, command dispatch, and assertions.
- Uses the sibling fixture sources and Makefile in the same test directory when `self.build()` is present.
- Relies on LLDB SB API objects such as `lldb.SBFileSpec` when source breakpoints or targets are created.

## Integration Points

- Representative debugger commands under test: `expr int $i = i`, `$i == i`, `bool`, `true`, `$i + 1`, `int`, `6`, `$i + 3`, `8`, `$1 + $2`.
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
