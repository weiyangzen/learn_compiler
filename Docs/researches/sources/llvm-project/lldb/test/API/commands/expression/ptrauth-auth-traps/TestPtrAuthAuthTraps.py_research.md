# Research: sources/llvm-project/lldb/test/API/commands/expression/ptrauth-auth-traps/TestPtrAuthAuthTraps.py

## Purpose

Tests that the expression evaluator traps on ptrauth authentication failures when -fptrauth-auth-traps is enabled.  Auth traps cause aut* instructions to be followed by a brk trap that fires on authentication failure. It belongs to the LLDB API test suite and narrows coverage to the `ptrauth-auth-traps` fixture without defining production debugger code.

## Important APIs/Data Structures

- Test classes: `TestPtrAuthAuthTraps(Arm64eTestBase)`.
- Test/helper methods: `test_static_function_pointer`, `test_indirect_call_through_caller`.
- Decorators and categories: none found.
- LLDB/test calls used heavily: `self.build`, `lldbutil.run_to_source_breakpoint`, `self.expect`, `lldb.SBFileSpec`.
- Assertions/check helpers: command expectations via TestBase helpers.

## Control Flow

- Test flow builds the local fixture with `self.build()` before creating a target or launching the inferior.
- The test stops at a source breakpoint before issuing debugger commands, so expression/frame/memory state is deterministic.
- Command output is checked with `self.expect`, including success substrings and expected error paths.

## Dependencies

- Python imports: `lldb`, `lldbsuite.test.decorators`, `lldbsuite.test.lldbtest`, `lldbsuite.test`, `lldbsuite.test.lldbarm64e`.
- Depends on `lldbsuite.test.lldbtest.TestBase`/`PExpectTest` behavior for build directories, command dispatch, and assertions.
- Uses the sibling fixture sources and Makefile in the same test directory when `self.build()` is present.
- Relies on LLDB SB API objects such as `lldb.SBFileSpec` when source breakpoints or targets are created.

## Integration Points

- Representative debugger commands under test: `expression -- static int (*bad)(int, int) = (int (*)(int, int))__builtin_ptrauth_sign_unauthenticated(__builtin_ptrauth_strip((void *)&add, 0), 0, 42); bad(5, 6)`, `execution was interrupted`, `expression -- int (*bad)(int, int) = (int (*)(int, int))__builtin_ptrauth_sign_unauthenticated(__builtin_ptrauth_strip((void *)&add, 0), 0, 42); caller(bad, 2, 3)`.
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
