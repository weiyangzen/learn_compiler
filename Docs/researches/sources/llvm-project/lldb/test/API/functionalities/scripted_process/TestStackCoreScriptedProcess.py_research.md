# Research: sources/llvm-project/lldb/test/API/functionalities/scripted_process/TestStackCoreScriptedProcess.py

## Purpose
LLDB API test module for the `scripted_process` scenario. It drives the debugger through the lldbsuite harness and records the expected user-visible behavior for this feature.

## Important APIs/Data Structures
- Classes: `StackCoreScriptedProcesTestCase`
- Test entry points: `test_launch_scripted_process_stack_frames`
- Script/callback methods: `get_module_with_name`
- LLDB Python API symbols used: `lldb.SBFileSpec`, `lldb.SBStructuredData`, `lldb.SBLaunchInfo`, `lldb.SBError`, `lldb.eStopReasonException`, `lldb.eStopReasonSignal`
- Harness checks include: `assertTrue`, `assertSuccess`, `assertEqual`, `assertFalse`, `assertIn`, `assertGreater`

## Control Flow
- The lldbsuite runner discovers the `test*` methods, applies decorators, builds or prepares the target, then executes LLDB commands/API calls before checking assertions.
- Important `runCmd` paths include: `process save-core -s stack  `.
- LLDB calls into the scripted object through well-known plugin callbacks, so object construction and callback return values form the observable control flow.

## Dependencies
- Imports: `import os, json, tempfile`, `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`, `from lldbsuite.test import lldbtest`
- Decorators/conditions: `@skipUnlessDarwin`, `@skipIfRemote`, `@skipIfAsan`, `@skipIfDarwin`
- Depends on LLDB scripted plugin base classes: `ScriptedProcess`, `ScriptedThread`

## Integration Points
- Integrated by lldbsuite test discovery as an API test file.
- Coordinates with same-directory build inputs, scripted helper modules, or fixture programs named in commands and file specs.

## Risks
- Thread timing and selected-thread state can make failures order-dependent.
- Platform/compiler skip and expected-failure decorators document known portability limits.
- Scripted plugin callbacks must match LLDB expectations exactly; missing or malformed returns usually fail at runtime.

## Test and Build Signals
- Passing signal is completion of: `test_launch_scripted_process_stack_frames`
- Assertions and `expect` checks provide the primary validation signal.
- Uses the lldbsuite build step before exercising LLDB behavior.
