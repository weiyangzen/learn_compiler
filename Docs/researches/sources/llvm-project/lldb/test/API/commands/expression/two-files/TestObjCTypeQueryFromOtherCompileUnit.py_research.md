# Research: sources/llvm-project/lldb/test/API/commands/expression/two-files/TestObjCTypeQueryFromOtherCompileUnit.py

## Purpose

Regression test for <rdar://problem/8981098>:  The expression parser's type search only looks in the current compilation unit for types. It belongs to the LLDB API test suite and narrows coverage to the `two-files` fixture without defining production debugger code.

## Important APIs/Data Structures

- Test classes: `ObjCTypeQueryTestCase(TestBase)`.
- Test/helper methods: `setUp`, `test`.
- Decorators and categories: none found.
- LLDB/test calls used heavily: `self.runCmd`, `add_test_categories`, `TestBase.setUp`, `line_number`, `self.build`, `lldbutil.run_break_set_by_file_and_line`, `self.expect`, `self.getBuildArtifact`.
- Assertions/check helpers: command expectations via TestBase helpers.

## Control Flow

- `setUp` prepares shared build artifacts, source locations, or command state before individual test methods run.
- Test flow builds the local fixture with `self.build()` before creating a target or launching the inferior.
- The test stops at a source breakpoint before issuing debugger commands, so expression/frame/memory state is deterministic.
- Command output is checked with `self.expect`, including success substrings and expected error paths.

## Dependencies

- Python imports: `lldb`, `lldbsuite.test.decorators`, `lldbsuite.test.lldbtest`, `lldbsuite.test`.
- Depends on `lldbsuite.test.lldbtest.TestBase`/`PExpectTest` behavior for build directories, command dispatch, and assertions.
- Uses the sibling fixture sources and Makefile in the same test directory when `self.build()` is present.
- Relies on LLDB SB API objects such as `lldb.SBFileSpec` when source breakpoints or targets are created.

## Integration Points

- Representative debugger commands under test: `file`, `a.out`, `run`, `settings set target.prefer-dynamic-value no-dynamic-values`, `expression (NSArray*)array_token`, `(NSArray *) $0 = 0x`.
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
