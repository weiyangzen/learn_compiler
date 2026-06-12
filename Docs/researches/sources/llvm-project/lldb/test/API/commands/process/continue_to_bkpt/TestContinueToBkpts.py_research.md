# Research: sources/llvm-project/lldb/test/API/commands/process/continue_to_bkpt/TestContinueToBkpts.py

## Purpose
This Python LLDB API test covers LLDB process continue-to-breakpoint command behavior. It is a test-suite entry point rather than production debugger logic: the file drives LLDB commands or SB API calls and asserts command output, state changes, or generated target-side artifacts.

## Important APIs/data structures
- Test harness classes/functions: `TestContinueToBkpts`, `test_continue_to_breakpoints`, `setUp`, `continue_and_check`, `do_test_continue_to_breakpoint`.
- Imports/dependencies declared by the file: `lldb`, `lldbsuite.test.decorators.*`, `lldbsuite.test.lldbtest.*`, `lldbsuite.test`.
- Decorators and platform gates: `add_test_categories(['pyapi'])`.
- Notable helper/API calls: `self.build`, `self.do_test_continue_to_breakpoint`, `lldb.SBFileSpec`, `self.expect`, `self.assertStopReason`, `self.assertEqual`, `self.assertTrue`, `self.assertFalse`, `lldbutil.run_to_source_breakpoint`, `self.assertGreater`, `self.continue_and_check`.

## Control flow
- The harness instantiates the `TestBase` subclass and runs methods whose names begin with `test`.
- Test methods found here: `test_continue_to_breakpoints`.
- Setup helpers, if present, prepare build artifacts, select targets/platforms, or register cleanup hooks before issuing LLDB commands.
- Assertions use `self.expect`, `self.runCmd`, SB process/target objects, and `lldbutil` helpers to compare debugger state against expected command behavior.

## Dependencies
- Depends on the LLDB Python test framework modules imported above.
- Depends on any sibling fixtures referenced by commands in this directory, commonly a Makefile-built executable, output files in the process working directory, or target-side synchronization files.
- Platform decorators in this file are part of the dependency contract because they describe required OS, architecture, debug-server, signal, thread, or remote-debugging capabilities.

## Integration points
- Integrates with the LLDB API test runner through the `TestBase` subclass and decorators.
- Exercises command interpreter paths through these representative command strings:
- `process continue -b {0}`
- `process continue -b {0}.1`
- `process continue -b disabled`
- `process continue -b {0}.{1}`
- Integrates with LLDB target/process/platform state by creating targets, launching or attaching processes, and inspecting command output/state transitions.

## Risks
- The test can be sensitive to host OS restrictions, remote-vs-local mode, debugger-server availability, timing, process permissions, and architecture-specific register support.
- Assertions based on command text are brittle if LLDB diagnostics or formatting change without preserving tested substrings.
- Any target-side file or process synchronization must remain deterministic enough for the test runner timeout model.

## Test/build signals
- Source size: 200 lines, 7870 bytes.
- Build signal comes from the LLDB API test runner and any Makefile or fixture in the same listed test directory.
- Successful execution is indicated by all `self.expect` checks passing and by helper calls observing the expected LLDB process/platform/register/session/settings state.
