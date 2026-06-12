# Research: sources/llvm-project/lldb/test/API/commands/gui/basicdebug/TestGuiBasicDebug.py

## Purpose

Test the 'gui' shortcuts 's','n','f','u','d' (step in, step over, step out, up, down) It belongs to the LLDB API test suite and narrows coverage to the `basicdebug` fixture without defining production debugger code.

## Important APIs/Data Structures

- Test classes: `TestGuiBasicDebugCommandTest(PExpectTest)`.
- Test/helper methods: `test_gui`.
- Decorators and categories: `skipIfAsan`, `skipIfCursesSupportMissing`.
- LLDB/test calls used heavily: `self.child.send`, `self.child.expect`, `self.expect`, `self.child.expect_exact`, `skipIf`, `self.build`, `self.launch`, `encode`, `self.child.sendline`, `self.expect_prompt`.
- Assertions/check helpers: command expectations via TestBase helpers.

## Control Flow

- Test flow builds the local fixture with `self.build()` before creating a target or launching the inferior.
- PExpect-based flow launches an interactive LLDB session and drives terminal input/output directly.
- Command output is checked with `self.expect`, including success substrings and expected error paths.

## Dependencies

- Python imports: `lldb`, `lldbsuite.test.decorators`, `lldbsuite.test.lldbtest`, `lldbsuite.test.lldbpexpect`.
- Depends on `lldbsuite.test.lldbtest.TestBase`/`PExpectTest` behavior for build directories, command dispatch, and assertions.
- Uses the sibling fixture sources and Makefile in the same test directory when `self.build()` is present.
- Relies on LLDB SB API objects such as `lldb.SBFileSpec` when source breakpoints or targets are created.

## Integration Points

- Representative debugger commands under test: `br set -f main.c -p "// Break here"`, `Breakpoint 1`, `address =`, `run`, `stop reason =`, `return 1; // In function[^`, `<<< Thread 1: step out`, `<<< Thread 1: step in`, `// Dummy command 1[^`, `// In func_up`.
- Integrated with the LLDB API test runner, which discovers `TestBase` subclasses and invokes methods named `test*`.
- Build artifacts are resolved through harness helpers such as `getBuildArtifact`, `createTestTarget`, or `run_to_source_breakpoint` when present.

## Risks

- String-matched command output can become brittle if LLDB wording changes while behavior remains correct.
- Expression and frame tests depend on precise stop locations and variable availability in debug info.
- Decorator-gated tests may silently skip on unsupported architectures, OSes, remote configurations, or missing optional runtime support.
- Interactive PExpect tests are sensitive to terminal dimensions, curses support, and timing under sanitizers or loaded machines.

## Test and Build Signals

- A passing signal is successful discovery and execution by the LLDB API test runner.
- Build signal: `self.build()` completes for the sibling fixture when the test needs an inferior.
- Runtime signal: every `expect`, `expect_expr`, or assertion observes the requested result values, substrings, errors, or child values.
- Skip/xfail decorators are part of the expected signal on unsupported targets and should be preserved when interpreting results.
