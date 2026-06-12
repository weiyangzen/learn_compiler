# Research: sources/llvm-project/lldb/test/API/functionalities/scripted_frame_provider/circular_dependency/TestFrameProviderCircularDependency.py

## Purpose
Regression-tests scripted frame providers that call LLDB APIs from provider initialization or frame synthesis without deadlocking on circular dependencies.

## Important APIs and Data Structures
The tests import `frame_provider.py`, register providers that evaluate expressions or run commands during provider callbacks, and inspect synthetic frame names and stack state. Imports/dependencies visible in the file are `import os`, `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import TestBase`, `from lldbsuite.test import lldbutil`. Decorators and gates include `@expectedFailureAll(oslist=["linux"], archs=["arm$"])`, `@expectedFailureAll(oslist=["windows"], bugnumber="llvm.org/pr24778")`. Test methods covered here are `test_circular_dependency_with_function_replacement`, `test_circular_dependency_handle_command_in_init`, `test_circular_dependency_evaluate_expression_in_get_frame`. Command strings referenced include `Build, launch and stop at the breakpoint in bar(). Returns (target, thread).`, `Should have 1 breakpoint location`, `command script import`.

## Control Flow
Each scenario launches to a known breakpoint, installs a provider with behavior that re-enters LLDB, then forces stack materialization to confirm circular dependency handling remains bounded.

## Dependencies
Dependencies are limited to modules imported in the file plus sibling fixture files referenced by build or script-import paths. The observed imports are `import os`, `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import TestBase`, `from lldbsuite.test import lldbutil`.

## Integration Points
It integrates the scripted frame provider bridge with command handling, expression evaluation, and stack-frame object materialization.

## Risks
Risks center on platform/architecture gating, asynchronous stop-state assumptions, brittle command-output text, and fixture drift between the test driver and compiled or YAML inputs.

## Test and Build Signals
Signals are the LLDB API test itself, successful fixture build where `self.build()` is used, expected decorator skips/failures, and assertion coverage over process state or command output.
