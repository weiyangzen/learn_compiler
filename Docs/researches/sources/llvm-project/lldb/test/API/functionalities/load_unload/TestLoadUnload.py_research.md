# Research: sources/llvm-project/lldb/test/API/functionalities/load_unload/TestLoadUnload.py

## Purpose
- Test driver for tests LLDB load/unload commands and dynamic library module tracking.
- The file belongs to the `load_unload` fixture area and should be read with the companion files in the same listed subset.

## Important APIs/Data Structures
- Defines `LoadUnloadTestCase(TestBase)` as a test/plugin class.
- Key callable: `LoadUnloadTestCase.setUp`.
- Key callable: `LoadUnloadTestCase.setup_test`.
- Key callable: `LoadUnloadTestCase.copy_shlibs_to_remote`.
- Key callable: `LoadUnloadTestCase.setSvr4Support`.
- Key callable: `LoadUnloadTestCase.test_modules_search_paths`.
- Key callable: `LoadUnloadTestCase.test_dyld_library_path`.
- Key callable: `LoadUnloadTestCase.test_lldb_process_load_and_unload_commands`.
- Key callable: `LoadUnloadTestCase.test_lldb_process_load_and_unload_commands_with_svr4`.
- Key callable: `LoadUnloadTestCase.run_lldb_process_load_and_unload_commands`.
- Key callable: `LoadUnloadTestCase.test_load_unload`.
- Key callable: `LoadUnloadTestCase.test_load_unload_with_svr4`.
- Key callable: `LoadUnloadTestCase.run_load_unload`.
- Key callable: `LoadUnloadTestCase.test_step_over_load`.
- Key callable: `LoadUnloadTestCase.test_step_over_load_with_svr4`.
- Uses LLDB API entry point `lldbutil.mkdir_p`.
- Uses LLDB API entry point `lldbutil.run_break_set_by_file_and_line`.
- Uses LLDB API entry point `lldbutil.run_break_set_by_symbol`.
- Uses LLDB API entry point `lldbutil.check_breakpoint`.
- Uses LLDB API entry point `lldb.remote_platform.GetWorkingDirectory`.
- Uses LLDB API entry point `lldbutil.join_remote_paths`.
- Uses LLDB API entry point `lldb.remote_platform.Put`.
- Uses LLDB API entry point `lldb.remote_platform.MakeDirectory`.
- Uses LLDB API entry point `lldb.SBFileSpec`.
- Command/test helper call: `self.build`.
- Command/test helper call: `self.runCmd`.
- Command/test helper call: `self.expect`.

## Control Flow
- Setup/build methods prepare the fixture through `self.build()`, `file`, target creation, source breakpoints, or launch info.
- Test methods drive LLDB through SB API calls and command-interpreter helpers, then assert process state, breakpoints, symbols, types, memory, or command output.
- Decorators gate platform, architecture, debug-info, or expected-failure cases so the test runs only where the fixture behavior is supported.

## Dependencies
- Depends on `os`.
- Depends on `re`.
- Depends on `lldb`.
- Depends on `from lldbsuite.test.decorators import *`.
- Depends on `from lldbsuite.test.lldbtest import *`.
- Depends on `from lldbsuite.test import lldbutil`.
- Applies decorator/condition `skipIfTargetDoesNotSupportSharedLibraries()`.
- Applies decorator/condition `expectedFailureAll(oslist=['freebsd', 'linux', 'netbsd'])`.
- Applies decorator/condition `skipIfRemote`.
- Applies decorator/condition `skipIfWindows`.
- Applies decorator/condition `expectedFailureAndroid`.
- Applies decorator/condition `skipIfDarwinEmbedded`.
- Applies decorator/condition `expectedFailureAll(bugnumber='llvm.org/pr25805', hostoslist=['windows'], triple='.*-android')`.
- Applies decorator/condition `expectedFailureAll(oslist=['windows'])`.
- Applies decorator/condition `expectedFailureAll(oslist=['freebsd', 'linux', 'netbsd'], remote=False)`.
- Applies decorator/condition `expectedFailureAll(oslist=['windows'], archs=['aarch64'])`.

## Integration Points
- Integrates with the LLDB API test harness through `TestBase` conventions, build artifacts, and command execution.
- Pairs with source/build artifacts in `sources/llvm-project/lldb/test/API/functionalities/load_unload` from the provided file list.
- Uses fixture source comments, symbol names, JSON payloads, or process events as external observation points.

## Risks
- The test is sensitive to exact source markers, symbol names, stop reasons, and output substrings.
- Platform decorators encode known unsupported or flaky behavior; changing build flags or target triples can alter expectations.
- Async process tests, dynamic-loader tests, and remote tests can fail from timing or loader-path differences rather than core logic changes.

## Test and Build Signals
- Skip/expected-failure decorators are part of the tested contract and document platform coverage.
- Declares `NO_DEBUG_INFO_TESTCASE`, so the scenario does not depend on standard debug-info matrix expansion.
- Builds the local fixture through the LLDB test harness before creating targets or running commands.
