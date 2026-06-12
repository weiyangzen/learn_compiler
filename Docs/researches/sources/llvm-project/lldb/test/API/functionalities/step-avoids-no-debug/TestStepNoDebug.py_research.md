# Research: sources/llvm-project/lldb/test/API/functionalities/step-avoids-no-debug/TestStepNoDebug.py

## Purpose
LLDB API test module for the `step-avoids-no-debug` scenario. It drives the debugger through the lldbsuite harness and records the expected user-visible behavior for this feature.

## Important APIs/Data Structures
- Classes: `StepAvoidsNoDebugTestCase`
- Test entry points: `test_step_out_with_python`, `test_step_over_with_python`, `test_step_in_with_python`
- Script/callback methods: `get_to_starting_point`
- LLDB Python API symbols used: `lldb.SBFileSpec`
- Harness checks include: `assertNotEqual`, `assertEqual`, `assertIn`

## Control Flow
- The lldbsuite runner discovers the `test*` methods, applies decorators, builds or prepares the target, then executes LLDB commands/API calls before checking assertions.

## Dependencies
- Imports: `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`
- Decorators/conditions: `@add_test_categories(["pyapi"])`, `@expectedFailureAll`, `@decorators`

## Integration Points
- Integrated by lldbsuite test discovery as an API test file.
- Coordinates with same-directory build inputs, scripted helper modules, or fixture programs named in commands and file specs.

## Risks
- Thread timing and selected-thread state can make failures order-dependent.
- Platform/compiler skip and expected-failure decorators document known portability limits.

## Test and Build Signals
- Passing signal is completion of: `test_step_out_with_python`, `test_step_over_with_python`, `test_step_in_with_python`
- Assertions and `expect` checks provide the primary validation signal.
- Uses the lldbsuite build step before exercising LLDB behavior.
