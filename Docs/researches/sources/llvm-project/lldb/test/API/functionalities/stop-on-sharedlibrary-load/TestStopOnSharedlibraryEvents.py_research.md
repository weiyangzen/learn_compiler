# Research: sources/llvm-project/lldb/test/API/functionalities/stop-on-sharedlibrary-load/TestStopOnSharedlibraryEvents.py

## Purpose
LLDB API test module for the `stop-on-sharedlibrary-load` scenario. It drives the debugger through the lldbsuite harness and records the expected user-visible behavior for this feature.

## Important APIs/Data Structures
- Classes: `TestStopOnSharedlibraryEvents`
- Test entry points: `test_stopping_breakpoints`, `test_auto_continue`, `test_failing_condition`, `test_continue_callback`
- LLDB Python API symbols used: `lldb.SBFileSpec`, `lldb.eStateStopped`, `lldb.eStopReasonBreakpoint`
- Harness checks include: `assertGreater`, `assertState`, `assertEqual`, `assertTrue`, `assertStopReason`

## Control Flow
- The lldbsuite runner discovers the `test*` methods, applies decorators, builds or prepares the target, then executes LLDB commands/API calls before checking assertions.
- Important `runCmd` paths include: `settings set target.process.stop-on-sharedlibrary-events 1`.

## Dependencies
- Imports: `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`
- Decorators/conditions: `@skipIfTargetDoesNotSupportSharedLibraries()`, `@skipIfRemote`, `@skipIfWindows`, `@no_debug_info_test`

## Integration Points
- Integrated by lldbsuite test discovery as an API test file.
- Coordinates with same-directory build inputs, scripted helper modules, or fixture programs named in commands and file specs.

## Risks
- Thread timing and selected-thread state can make failures order-dependent.
- Platform/compiler skip and expected-failure decorators document known portability limits.

## Test and Build Signals
- Passing signal is completion of: `test_stopping_breakpoints`, `test_auto_continue`, `test_failing_condition`, `test_continue_callback`
- Assertions and `expect` checks provide the primary validation signal.
- Uses the lldbsuite build step before exercising LLDB behavior.
