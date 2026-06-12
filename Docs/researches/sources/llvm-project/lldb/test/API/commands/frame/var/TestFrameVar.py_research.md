# Research: sources/llvm-project/lldb/test/API/commands/frame/var/TestFrameVar.py

## Purpose

Make sure the frame variable -g, -a, and -l flags work. It belongs to the LLDB API test suite and narrows coverage to the `var` fixture without defining production debugger code.

## Important APIs/Data Structures

- Test classes: `TestFrameVar(TestBase)`.
- Test/helper methods: `test_frame_var`, `do_test`, `check_frame_variable_errors`, `test_darwin_dwarf_missing_obj`, `test_darwin_dwarf_obj_mod_time_mismatch`, `test_gline_tables_only`, `test_fission_missing_dwo`, `test_fission_invalid_dwo_objectfile`.
- Decorators and categories: `skipIfRemote`, `skipUnlessDarwin`, `skipIfWindows`.
- LLDB/test calls used heavily: `self.assertIn`, `self.getBuildArtifact`, `self.assertNotIn`, `self.assertEqual`, `self.build`, `lldbutil.run_to_name_breakpoint`, `self.check_frame_variable_errors`, `interp.HandleCommand`, `command_result.GetOutput`, `data.GetValueForKey`.
- Assertions/check helpers: `self.assertEqual`, `self.assertIn`, `self.assertNotIn`, `self.assertGreaterEqual`, `self.assertTrue`.

## Control Flow

- Test flow builds the local fixture with `self.build()` before creating a target or launching the inferior.
- The test stops at a source breakpoint before issuing debugger commands, so expression/frame/memory state is deterministic.
- Command output is checked with `self.expect`, including success substrings and expected error paths.

## Dependencies

- Python imports: `lldb`, `lldbsuite.test.lldbutil`, `lldbsuite.test.decorators`, `lldbsuite.test.lldbtest`, `os`, `shutil`, `time`.
- Depends on `lldbsuite.test.lldbtest.TestBase`/`PExpectTest` behavior for build directories, command dispatch, and assertions.
- Uses the sibling fixture sources and Makefile in the same test directory when `self.build()` is present.
- Relies on LLDB SB API objects such as `lldb.SBFileSpec` when source breakpoints or targets are created.

## Integration Points

- Representative debugger commands under test: `frame var --regex g_`, `g_var`, `frame var --regex argc --no-args`, `no variables matched the regular expression 'argc'`.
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
