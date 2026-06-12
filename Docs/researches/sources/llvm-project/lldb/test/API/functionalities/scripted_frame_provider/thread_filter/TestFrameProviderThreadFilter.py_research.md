# Research: sources/llvm-project/lldb/test/API/functionalities/scripted_frame_provider/thread_filter/TestFrameProviderThreadFilter.py

## Purpose
LLDB API test module for the `scripted_frame_provider / thread_filter` scenario. It drives the debugger through the lldbsuite harness and records the expected user-visible behavior for this feature.

## Important APIs/Data Structures
- Classes: `FrameProviderThreadFilterTestCase`
- Test entry points: `test_bt_provider_star_with_thread_filter`
- LLDB Python API symbols used: `lldb.SBFileSpec`, `lldb.SBError`, `lldb.SBStructuredData`
- Harness checks include: `assertEqual`, `assertTrue`, `expect`

## Control Flow
- The lldbsuite runner discovers the `test*` methods, applies decorators, builds or prepares the target, then executes LLDB commands/API calls before checking assertions.
- Important `runCmd` paths include: `command script import `.
- Important `expect` command checks include: `bt`.
- LLDB calls into the scripted object through well-known plugin callbacks, so object construction and callback return values form the observable control flow.

## Dependencies
- Imports: `import os`, `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import TestBase`, `from lldbsuite.test import lldbutil`
- Decorators/conditions: `@skipIf`, `@skipIf(oslist=["windows"], bugnumber="github.com/llvm/llvm-project/issues/191222")`
- Depends on LLDB scripted plugin base classes: `ScriptedFrame`, `ScriptedFrameProvider`

## Integration Points
- Integrated by lldbsuite test discovery as an API test file.
- Coordinates with same-directory build inputs, scripted helper modules, or fixture programs named in commands and file specs.

## Risks
- Thread timing and selected-thread state can make failures order-dependent.
- Platform/compiler skip and expected-failure decorators document known portability limits.
- Scripted plugin callbacks must match LLDB expectations exactly; missing or malformed returns usually fail at runtime.

## Test and Build Signals
- Passing signal is completion of: `test_bt_provider_star_with_thread_filter`
- Assertions and `expect` checks provide the primary validation signal.
- Uses the lldbsuite build step before exercising LLDB behavior.
