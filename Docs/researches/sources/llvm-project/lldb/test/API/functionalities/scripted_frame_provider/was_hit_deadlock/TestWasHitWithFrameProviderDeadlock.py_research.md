# Research: sources/llvm-project/lldb/test/API/functionalities/scripted_frame_provider/was_hit_deadlock/TestWasHitWithFrameProviderDeadlock.py

## Purpose
LLDB API test module for the `scripted_frame_provider / was_hit_deadlock` scenario. It drives the debugger through the lldbsuite harness and records the expected user-visible behavior for this feature.

## Important APIs/Data Structures
- Classes: `TestWasHitWithFrameProviderDeadlock`
- Test entry points: `test_was_hit_with_frame_provider_no_deadlock`
- LLDB Python API symbols used: `lldb.process`, `lldb.SBError`, `lldb.SBStructuredData`, `lldb.SBStream`, `lldb.SBFileSpecList`, `lldb.eStateStopped`, `lldb.eStopReasonBreakpoint`
- Harness checks include: `assertTrue`, `assertNotEqual`, `assertGreater`, `assertState`, `assertEqual`

## Control Flow
- The lldbsuite runner discovers the `test*` methods, applies decorators, builds or prepares the target, then executes LLDB commands/API calls before checking assertions.
- Important `runCmd` paths include: `command script import `; `command script import `.
- LLDB calls into the scripted object through well-known plugin callbacks, so object construction and callback return values form the observable control flow.

## Dependencies
- Imports: `import os`, `import lldb`, `import lldbsuite.test.lldbutil as lldbutil`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`
- Decorators/conditions: `@expectedFailureAll(oslist=["windows"], bugnumber="llvm.org/pr24528")`
- Depends on LLDB scripted plugin base classes: `ScriptedFrame`, `ScriptedFrameProvider`

## Integration Points
- Integrated by lldbsuite test discovery as an API test file.
- Coordinates with same-directory build inputs, scripted helper modules, or fixture programs named in commands and file specs.

## Risks
- Thread timing and selected-thread state can make failures order-dependent.
- Platform/compiler skip and expected-failure decorators document known portability limits.
- Scripted plugin callbacks must match LLDB expectations exactly; missing or malformed returns usually fail at runtime.
- The test intentionally stresses breakpoint/frame-provider reentrancy, so lock ordering regressions are a primary risk.

## Test and Build Signals
- Passing signal is completion of: `test_was_hit_with_frame_provider_no_deadlock`
- Assertions and `expect` checks provide the primary validation signal.
- Uses the lldbsuite build step before exercising LLDB behavior.
