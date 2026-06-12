# Research: sources/llvm-project/lldb/test/API/macosx/find-dsym/deep-bundle/TestDeepBundle.py

## Purpose
This Python test harness validates the `find-dsym/deep-bundle` Darwin LLDB behavior through `DeepBundleTestCase(TestBase)`. It drives the LLDB test framework, builds the local fixture when needed, and asserts debugger-visible state such as images, breakpoints, registers, stop reasons, core files, or launch behavior for this scenario.

## Important APIs/Data Structures
- `DeepBundleTestCase(TestBase)`
- `setUp(self)`
- `tearDown(self)`
- `test_attach_and_check_dsyms(self)`
- `self.source`
- `self.dbg.GetSelectedTarget`
- `self.getBuildArtifact`
- `self.build`
- `lldbutil.append_to_process_working_directory`
- `self.addTearDownHook`
- `self.run_platform_command`
- `self.spawnSubprocess`

## Control Flow
The test flow is organized around decorators and `TestBase` methods. Decorators gate execution to relevant hosts, architectures, compiler versions, simulator families, or debug-info modes. The methods then call build helpers, create or launch targets, set breakpoints or settings, perform debugger actions, and finish with `expect` or SB API assertions. Key methods/commands seen here:
- `self.build()`
- `"settings set target.exec-search-paths "`
- `self.runCmd(settings_str)`
- `self.runCmd("process attach -p " + str(popen.pid))`
- `"Check that we found the framework loaded in lldb's image list",`

## Dependencies
- `from time import sleep`
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `@skipIfRemote`
- `@skipUnlessDarwin`
- `@skipIf(debug_info=no_match(["dsym"]))`

## Integration Points
Integrates with LLDB's API test runner, `Makefile.rules`, the companion files in `find-dsym/deep-bundle`, and Darwin-specific debugserver/Mach-O facilities. Command strings and SB API calls connect the Python assertions to the native fixture outputs. Notable literals include:
- `deep-bundle`
- `main.c`
- `Test attach to binary, see if the framework dSYM is found`
- `/hide.app`
- `Should have a valid Target after attaching to process`
- `setup_is_complete`
- `Check that inferior process has completed setup`
- `Check that we found the framework loaded in lldb's image list`
- `token_pid_%d`
- `settings set target.exec-search-paths`
- `process attach -p`
- `MyFramework`
- `Check that we found the dSYM for the bundle that was loaded`
- `dsym`

## Risks
The test is sensitive to Darwin-only services, exact architecture availability, debugserver behavior, codesigning, dSYM/core-file discovery, and LLDB command-output formatting. Skip decorators reduce false failures, but changes to command text, register names, Mach-O load-command interpretation, or platform version reporting can break the assertions even when the fixture still builds.

## Test and Build Signals
Build and execution are signaled through `self.build()`, `runCmd`, SB API state checks, and `expect` assertions in this file. Passing evidence is usually a successful build plus expected command output or SB object state; failure modes include skipped decorators, failed launch/attach/core load, missing modules, unexpected stop reason, or mismatched textual output.
