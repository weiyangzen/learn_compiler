# Research: sources/llvm-project/lldb/test/API/functionalities/single-thread-step/TestSingleThreadStepTimeout.py

## Purpose
LLDB API test module for the `single-thread-step` scenario. It drives the debugger through the lldbsuite harness and records the expected user-visible behavior for this feature.

## Important APIs/Data Structures
- Classes: `SingleThreadStepTimeoutTestCase`
- Test entry points: `test_step_over_deadlock_small_timeout_fast_stepping`, `test_step_over_deadlock_small_timeout_slow_stepping`, `test_step_over_deadlock_large_timeout_fast_stepping`, `test_step_over_deadlock_large_timeout_slow_stepping`, `test_step_over_multi_calls_small_timeout_fast_stepping`, `test_step_over_multi_calls_small_timeout_slow_stepping`, `test_step_over_multi_calls_large_timeout_fast_stepping`, `test_step_over_multi_calls_large_timeout_slow_stepping`, `test_step_over_deadlock_with_inner_breakpoint_continue`, `test_step_over_deadlock_with_inner_breakpoint_step`, ...
- LLDB Python API symbols used: `lldb.SBFileSpec`, `lldb.eOnlyThisThread`, `lldb.SBFileSpecList`, `lldb.eStopReasonBreakpoint`, `lldb.eStateStopped`, `lldb.eStopReasonPlanComplete`, `lldb.eStateRunning`, `lldb.eStopReasonSignal`
- Harness checks include: `assertNotEqual`, `assertEqual`, `assertTrue`, `assertStopReason`, `assertState`

## Control Flow
- The lldbsuite runner discovers the `test*` methods, applies decorators, builds or prepares the target, then executes LLDB commands/API calls before checking assertions.

## Dependencies
- Imports: `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`
- Decorators/conditions: `@skipIfTargetDoesNotSupportThreads()`, `@skipIfWindows`

## Integration Points
- Integrated by lldbsuite test discovery as an API test file.
- Coordinates with same-directory build inputs, scripted helper modules, or fixture programs named in commands and file specs.

## Risks
- Thread timing and selected-thread state can make failures order-dependent.
- Platform/compiler skip and expected-failure decorators document known portability limits.

## Test and Build Signals
- Passing signal is completion of: `test_step_over_deadlock_small_timeout_fast_stepping`, `test_step_over_deadlock_small_timeout_slow_stepping`, `test_step_over_deadlock_large_timeout_fast_stepping`, `test_step_over_deadlock_large_timeout_slow_stepping`, `test_step_over_multi_calls_small_timeout_fast_stepping`, `test_step_over_multi_calls_small_timeout_slow_stepping`, `test_step_over_multi_calls_large_timeout_fast_stepping`, `test_step_over_multi_calls_large_timeout_slow_stepping`, ...
- Assertions and `expect` checks provide the primary validation signal.
- Uses the lldbsuite build step before exercising LLDB behavior.
