# Research: sources/llvm-project/lldb/test/API/commands/platform/basic/TestPlatformPython.py

## Purpose

Test the lldb platform Python API. It belongs to the LLDB API test suite and narrows coverage to the `basic` fixture without defining production debugger code.

## Important APIs/Data Structures

- Test classes: `PlatformPythonTestCase(TestBase)`.
- Test/helper methods: `test_platform_list`, `test_host_is_connected`, `test_available_platform_list`, `test_shell_interpreter`.
- Decorators and categories: `no_debug_info_test`, `skipIfRemote`.
- LLDB/test calls used heavily: `self.assertTrue`, `add_test_categories`, `self.assertEqual`, `self.dbg.GetNumPlatforms`, `self.dbg.GetPlatformAtIndex`, `self.assertIn`, `platform_data.GetValueForKey`, `self.assertGreater`, `self.dbg.GetAvailablePlatformInfoAtIndex`, `self.dbg.GetSelectedPlatform`.
- Assertions/check helpers: `self.assertGreater`, `self.assertTrue`, `self.assertNotEqual`, `self.assertEqual`, `self.assertIn`, `self.assertSuccess`.

## Control Flow

- Test flow builds the local fixture with `self.build()` before creating a target or launching the inferior.

## Dependencies

- Python imports: `lldb`, `lldbsuite.test.decorators`, `lldbsuite.test.lldbtest`, `lldbsuite.test`.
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
