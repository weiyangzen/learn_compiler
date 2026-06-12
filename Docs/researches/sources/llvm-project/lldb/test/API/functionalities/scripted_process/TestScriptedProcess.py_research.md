# Research: sources/llvm-project/lldb/test/API/functionalities/scripted_process/TestScriptedProcess.py

## Purpose
LLDB API test module for the `scripted_process` scenario. It drives the debugger through the lldbsuite harness and records the expected user-visible behavior for this feature.

## Important APIs/Data Structures
- Classes: `ScriptedProcesTestCase`
- Test entry points: `test_python_plugin_package`, `test_missing_methods_scripted_register_context`, `test_invalid_scripted_register_context`, `test_scripted_process_and_scripted_thread`
- LLDB Python API symbols used: `lldb.plugins`, `lldb.SBLaunchInfo`, `lldb.SBError`, `lldb.SBAttachInfo`, `lldb.eStopReasonTrace`, `lldb.SBStructuredData`
- Harness checks include: `expect`, `assertTrue`, `assertFailure`, `assertIn`, `assertSuccess`, `assertEqual`, `assertIsInstance`, `assertFalse`, `assertStopReason`, `assertGreater`

## Control Flow
- The lldbsuite runner discovers the `test*` methods, applies decorators, builds or prepares the target, then executes LLDB commands/API calls before checking assertions.
- Important `runCmd` paths include: `log enable lldb script -f `; `command script import `; `settings set target.load-script-from-symbol-file true`; `log enable lldb thread -f `.
- Important `expect` command checks include: `script dir(lldb.plugins)`; `script dir(ScriptedProcess)`.
- LLDB calls into the scripted object through well-known plugin callbacks, so object construction and callback return values form the observable control flow.

## Dependencies
- Imports: `import os, shutil`, `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`, `from lldbsuite.test import lldbtest`, `import dummy_scripted_process`
- Decorators/conditions: `@skipIfTargetDoesNotSupportThreads()`, `@skipUnlessDarwin`, `@skipIfWindows`
- Depends on LLDB scripted plugin base classes: `ScriptedProcess`, `ScriptedThread`, `ScriptedFrame`

## Integration Points
- Integrated by lldbsuite test discovery as an API test file.
- Coordinates with same-directory build inputs, scripted helper modules, or fixture programs named in commands and file specs.

## Risks
- Thread timing and selected-thread state can make failures order-dependent.
- Platform/compiler skip and expected-failure decorators document known portability limits.
- Scripted plugin callbacks must match LLDB expectations exactly; missing or malformed returns usually fail at runtime.

## Test and Build Signals
- Passing signal is completion of: `test_python_plugin_package`, `test_missing_methods_scripted_register_context`, `test_invalid_scripted_register_context`, `test_scripted_process_and_scripted_thread`
- Assertions and `expect` checks provide the primary validation signal.
- Uses the lldbsuite build step before exercising LLDB behavior.
