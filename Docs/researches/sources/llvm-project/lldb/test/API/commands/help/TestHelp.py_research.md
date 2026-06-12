# Research: sources/llvm-project/lldb/test/API/commands/help/TestHelp.py

## Purpose

Test some lldb help commands.  See also CommandInterpreter::OutputFormattedHelpText(). It belongs to the LLDB API test suite and narrows coverage to the `help` fixture without defining production debugger code.

## Important APIs/Data Structures

- Test classes: `HelpCommandTestCase(TestBase)`.
- Test/helper methods: `test_simplehelp`, `test_help_on_help`, `test_help_arch`, `test_help_version`, `test_help_should_not_crash_lldb`, `test_help_memory_read_should_not_crash_lldb`, `test_help_should_not_hang_emacsshell`, `test_help_breakpoint_set`, `test_help_image_dump_symtab_should_not_crash`, `test_help_image_du_sym_is_ambiguous`.
- Decorators and categories: `no_debug_info_test`.
- LLDB/test calls used heavily: `self.expect`, `self.runCmd`, `self.addTearDownHook`, `options_lines.pop`, `line.startswith`, `range`, `self.res.GetOutput`, `got.split`, `splitlines`, `self.assertEqual`.
- Assertions/check helpers: `self.assertEqual`.

## Control Flow

- Command output is checked with `self.expect`, including success substrings and expected error paths.

## Dependencies

- Python imports: `os`, `lldb`, `lldbsuite.test.decorators`, `lldbsuite.test.lldbtest`, `lldbsuite.test`.
- Depends on `lldbsuite.test.lldbtest.TestBase`/`PExpectTest` behavior for build directories, command dispatch, and assertions.
- Uses the sibling fixture sources and Makefile in the same test directory when `self.build()` is present.
- Relies on LLDB SB API objects such as `lldb.SBFileSpec` when source breakpoints or targets are created.

## Integration Points

- Representative debugger commands under test: `help`, `Debugger commands:`, `help -a`, `next`, `help help`, `--hide-aliases`, `--hide-user-commands`, `help arch`, `arm`, `i386`.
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
