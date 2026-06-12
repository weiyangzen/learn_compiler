# Research: sources/llvm-project/lldb/test/API/commands/register/aarch64_sme_z_registers/save_restore/TestSMEZRegistersSaveRestore.py

## Purpose
This Python LLDB API test covers AArch64 SME/SVE Z and ZA register behavior. It is a test-suite entry point rather than production debugger logic: the file drives LLDB commands or SB API calls and asserts command output, state changes, or generated target-side artifacts.

## Important APIs/data structures
- Test harness classes/functions: `Mode`, `ZA`, `AArch64ZATestCase`, `get_supported_svg`, `read_vg`, `read_svg`, `make_za_value`, `check_za`, `check_za_disabled`, `make_zt0_value`, `check_zt0`, `check_zt0_disabled`, `za_expr_test_impl`, `test_za_expr_ssve_za_enabled`, `test_za_expr_ssve_za_disabled`, `test_za_expr_sve_za_enabled`, `test_za_expr_sve_za_disabled`, `test_za_expr_ssve_za_enabled_different_vl`, plus 4 more.
- Imports/dependencies declared by the file: `enum`, `lldb`, `lldbsuite.test.decorators.*`, `lldbsuite.test.lldbtest.*`, `lldbsuite.test`.
- Decorators and platform gates: `no_debug_info_test`, `skipIf(archs=no_match(['aarch64']))`, `skipIf(oslist=no_match(['linux']))`.
- Notable helper/API calls: `self.build`, `self.getBuildArtifact`, `self.runCmd`, `lldbutil.run_break_set_by_file_and_line`, `self.expect`, `self.match`, `self.assertIsNotNone`, `self.make_za_value`, `self.make_zt0_value`, `self.isAArch64SMEFA64`, `self.skipTest`, `self.get_supported_svg`, `self.read_vg`, `self.hasXMLSupport`, `self.isAArch64SME2`, `self.check_za`, `self.check_zt0`, `self.check_za_disabled`, plus 4 more.

## Control flow
- The harness instantiates the `TestBase` subclass and runs methods whose names begin with `test`.
- Test methods found here: `test_za_expr_ssve_za_enabled`, `test_za_expr_ssve_za_disabled`, `test_za_expr_sve_za_enabled`, `test_za_expr_sve_za_disabled`, `test_za_expr_ssve_za_enabled_different_vl`, `test_za_expr_ssve_za_disabled_different_vl`, `test_za_expr_sve_za_enabled_different_vl`, `test_za_expr_sve_za_disabled_different_vl`.
- Setup helpers, if present, prepare build artifacts, select targets/platforms, or register cleanup hooks before issuing LLDB commands.
- Assertions use `self.expect`, `self.runCmd`, SB process/target objects, and `lldbutil` helpers to compare debugger state against expected command behavior.

## Dependencies
- Depends on the LLDB Python test framework modules imported above.
- Depends on any sibling fixtures referenced by commands in this directory, commonly a Makefile-built executable, output files in the process working directory, or target-side synchronization files.
- Platform decorators in this file are part of the dependency contract because they describe required OS, architecture, debug-server, signal, thread, or remote-debugging capabilities.

## Integration points
- Integrates with the LLDB API test runner through the `TestBase` subclass and decorators.
- Exercises command interpreter paths through these representative command strings:
- `file`
- `settings set target.run-args 1 0 0 0`
- `run`
- `thread info 1`
- `register write vg {}`
- `breakpoint delete 1`
- `continue`
- `register read za`
- `register read zt0`
- `settings set target.run-args {} {} {} {}`
- `thread backtrace`
- `register read`
- `register read svcr`
- `expression {}()`
- Integrates with LLDB target/process/platform state by creating targets, launching or attaching processes, and inspecting command output/state transitions.

## Risks
- The test can be sensitive to host OS restrictions, remote-vs-local mode, debugger-server availability, timing, process permissions, and architecture-specific register support.
- Assertions based on command text are brittle if LLDB diagnostics or formatting change without preserving tested substrings.
- Any target-side file or process synchronization must remain deterministic enough for the test runner timeout model.

## Test/build signals
- Source size: 283 lines, 10045 bytes.
- Build signal comes from the LLDB API test runner and any Makefile or fixture in the same listed test directory.
- Successful execution is indicated by all `self.expect` checks passing and by helper calls observing the expected LLDB process/platform/register/session/settings state.
