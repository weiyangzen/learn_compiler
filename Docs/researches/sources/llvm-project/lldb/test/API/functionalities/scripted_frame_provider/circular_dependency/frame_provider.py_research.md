# Research: sources/llvm-project/lldb/test/API/functionalities/scripted_frame_provider/circular_dependency/frame_provider.py

## Purpose
Defines the LLDB API test driver `CustomScriptedFrame` for the `circular_dependency` scenario, coordinating build, launch, command, and assertion steps for the local fixture files.

## Important APIs and Data Structures
Important entry points include class definitions `CustomScriptedFrame`, `ScriptedFrameObjectProvider`, `HandleCommandInInitProvider`, `EvaluateExpressionInGetFrameProvider`, test/helper methods `__init__`, `get_id`, `get_pc`, `get_function_name`, `is_artificial`, `is_hidden`, `get_register_context`, `get_description`, `get_frame_at_index`, and LLDB public API references `SBStructuredData`, `SBCommandReturnObject`. Imports/dependencies visible in the file are `import lldb`, `from lldb.plugins.scripted_process import ScriptedFrame`, `from lldb.plugins.scripted_frame_provider import ScriptedFrameProvider`. Decorators and gates include `@staticmethod`. Command strings referenced include `Custom scripted frame with full control over frame behavior.`, `Return a description of this provider.`, `Provider that calls HandleCommand('bt') in __init__`.

## Control Flow
The test builds or opens the fixture, creates a target/process, drives LLDB through Python API calls or command strings, and asserts process state, frames, variables, modules, diagnostics, or command output.

## Dependencies
Dependencies are limited to modules imported in the file plus sibling fixture files referenced by build or script-import paths. The observed imports are `import lldb`, `from lldb.plugins.scripted_process import ScriptedFrame`, `from lldb.plugins.scripted_frame_provider import ScriptedFrameProvider`.

## Integration Points
The file integrates the local Makefile/source fixtures with `lldbsuite` decorators, `TestBase`, `lldbutil`, and the LLDB Python API.

## Risks
Risks center on platform/architecture gating, asynchronous stop-state assumptions, brittle command-output text, and fixture drift between the test driver and compiled or YAML inputs.

## Test and Build Signals
Signals are the LLDB API test itself, successful fixture build where `self.build()` is used, expected decorator skips/failures, and assertion coverage over process state or command output.
