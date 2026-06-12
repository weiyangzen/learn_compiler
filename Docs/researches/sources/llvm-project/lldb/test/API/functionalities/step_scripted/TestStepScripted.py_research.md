# Research: sources/llvm-project/lldb/test/API/functionalities/step_scripted/TestStepScripted.py

## Purpose
LLDB API test module for the `step_scripted` scenario. It drives the debugger through the lldbsuite harness and records the expected user-visible behavior for this feature.

## Important APIs/Data Structures
- Classes: `StepScriptedTestCase`
- Test entry points: `test_standard_step_out`, `test_scripted_step_out`, `test_step_single_instruction`, `test_step_single_instruction_with_step_over`, `test_misspelled_plan_name`, `test_checking_variable`, `test_checking_variable_cli`, `test_stop_others_from_command`
- LLDB Python API symbols used: `lldb.SBFileSpec`, `lldb.eInstructionControlFlowKindCall`, `lldb.SBCommandReturnObject`, `lldb.SBStructuredData`, `lldb.SBStream`, `lldb.eStateStopped`
- Harness checks include: `assertEqual`, `assertSuccess`, `assertIn`, `assertTrue`, `assertState`

## Control Flow
- The lldbsuite runner discovers the `test*` methods, applies decorators, builds or prepares the target, then executes LLDB commands/API calls before checking assertions.
- Important `runCmd` paths include: `command script import Steps.py`.
- LLDB calls into the scripted object through well-known plugin callbacks, so object construction and callback return values form the observable control flow.

## Dependencies
- Imports: `import threading`, `import lldb`, `import lldbsuite.test.lldbutil as lldbutil`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `import Steps`
- Decorators/conditions: `@skipIf(archs=no_match(["x86_64"]))`
- Depends on LLDB scripted plugin base classes: `ScriptedThread`

## Integration Points
- Integrated by lldbsuite test discovery as an API test file.
- Coordinates with same-directory build inputs, scripted helper modules, or fixture programs named in commands and file specs.

## Risks
- Thread timing and selected-thread state can make failures order-dependent.
- Platform/compiler skip and expected-failure decorators document known portability limits.
- Scripted plugin callbacks must match LLDB expectations exactly; missing or malformed returns usually fail at runtime.

## Test and Build Signals
- Passing signal is completion of: `test_standard_step_out`, `test_scripted_step_out`, `test_step_single_instruction`, `test_step_single_instruction_with_step_over`, `test_misspelled_plan_name`, `test_checking_variable`, `test_checking_variable_cli`, `test_stop_others_from_command`
- Assertions and `expect` checks provide the primary validation signal.
- Uses the lldbsuite build step before exercising LLDB behavior.
