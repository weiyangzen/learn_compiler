# Research: sources/llvm-project/lldb/test/API/windows/conpty/TestConPTY.py

## Purpose
- Covers a Windows-specific LLDB API scenario with platform decorators and process/module assertions.
- Test entry points include test_stdout_delivery, test_large_output, test_basic_output_without_vt_check, test_no_screen_clear_on_init.

## Important APIs/Data Structures
- Classes: ConPTYTestCase(TestBase).
- Functions/methods: setUp, tearDown, _strip_output, _run_to_exit, test_stdout_delivery, test_large_output, test_basic_output_without_vt_check, test_no_screen_clear_on_init.
- Key helper calls observed: setUp, pop, tearDown, sub, build, CreateTarget, assertTrue, SetAsync, LaunchSimple, assertState, GetSTDOUT, getBuildArtifact, get_process_working_directory, GetState, and 10 more.

## Control Flow
- The test builds local fixtures through `self.build()` before launching, attaching, or loading the resulting binary.
- The test creates an `SBTarget`, launches the inferior with an environment, and validates exit status or module state through the SB API.

## Dependencies
- Imports: lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest.
- Decorators/conditions: staticmethod, skipUnlessWindows, skipUnlessWindowsConPTY2022, skipIf(oslist=['windows'], archs=['aarch64'], bugnumber='#194069'), skipUnlessWindowsConPTY.
- Depends on the LLDB test runner conventions for build directories, platform selection, and assertion reporting.

## Integration Points
- Integrates by being discovered by `dotest`/the LLDB API test runner under its directory-based test layout.

## Risks
- Platform and architecture decorators are part of the contract; changing them can expose unsupported or flaky configurations.

## Test and Build Signals
- Discovered by the LLDB API suite as 4 test method(s).
- Successful `self.build()` and subsequent process launch/attach are required build signals.
- Assertions and `expect` calls provide pass/fail signals at runtime.
