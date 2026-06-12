# Research: sources/llvm-project/lldb/test/API/qemu/TestQemuLaunch.py

## Purpose
- Contains LLDB test case code for `TestQemuLaunch`, organized around `TestQemuLaunch`.
- It participates in QEMU remote debugging coverage, where process launch and connection details are part of the behavior under test.

## Important APIs/Data Structures
- `TestQemuLaunch` derives from `TestBase` and defines test entry points `test_basic_launch`, `test_stdio_pty`, `test_stdio_redirect`, `test_find_in_PATH`, `test_bad_emulator_path`, `test_extra_args`, `test_env_vars`, `test_arg0` among others; helper/setup methods include `set_emulator_setting`, `setUp`, `_create_target`, `_run_and_get_state`.
- Important API calls and harness hooks seen in the file include `self.runCmd`, `self.build`, `lldb.SBError`, `self.dbg.CreateTarget`, `info.SetArguments`, `target.Launch`, `target.GetLaunchInfo`, `lldb.SBListener`, `info.SetListener`, `self.dbg.SetAsync`, `lldbutil.expect_state_changes`, `lldb.SBLaunchInfo`, `info.GetEnvironment`, `env.Set`.
- Decorators constrain execution or expected outcomes: `skipIfRemote`, `skipIfWindows`.

## Control Flow
- The LLDB test runner instantiates the `TestBase`/DAP-derived class, applies skip/xfail decorators, runs any `setUp` helper, builds the local fixture, then executes each `test_*` method as an independent scenario.
- Runtime flow depends on launching or attaching to an inferior, stopping at a breakpoint/watchpoint/event, and validating state through SB API or DAP responses before continuing or exiting.
- Some checks route through LLDB command interpreter text commands, so command success and emitted output are part of the control path.

## Dependencies
- Imports: `lldb`, `unittest`, `os`, `json`, `stat`, `sys`, `from textwrap`, `lldbsuite.test.lldbutil`, `from lldbsuite.test.lldbtest`, `from lldbsuite.test.decorators`, `from lldbsuite.test.gdbclientutils`.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/qemu` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with LLDB public Python APIs (`SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`, `SBBreakpoint`, `SBWatchpoint`, or related handles as used by the calls above).
- Uses `lldbutil` helpers for common launch, breakpoint, file, formatter, or stopped-thread operations.

## Risks
- Platform decorators indicate known portability boundaries; removing or changing them can expose unsupported OS, architecture, debug-info, or runtime behavior.
- Remote debugging paths depend on QEMU/lldb-server availability, port allocation, and target platform setup.

## Test and Build Signals
- Test runner signal is the listed `test_*` methods: `test_basic_launch`, `test_stdio_pty`, `test_stdio_redirect`, `test_find_in_PATH`, `test_bad_emulator_path`, `test_extra_args`, `test_env_vars`, `test_arg0`, `test_sysroot`.
- Build signal is a successful LLDB API test-suite build of the local fixture before launch/attach.
- Assertions look for scenario-specific strings or state such as `qemu.py`, `qemu-user`, `-fake-arg fake-value`, `fake-value`, `settings clear target.env-vars`, `settings clear target.unset-env-vars`.
