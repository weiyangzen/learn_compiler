# Research: sources/llvm-project/lldb/test/API/functionalities/scripted_frame_provider/TestScriptedFrameProvider.py

## Purpose
Covers scripted frame provider behavior for replacing, prepending, appending, filtering, chaining, identifying, and invalidating synthetic stack frames.

## Important APIs and Data Structures
The file uses `target.RegisterScriptedFrameProvider`, provider IDs, `SBStructuredData`, stack-frame APIs, event listeners, and imported provider classes from the local scripted-frame provider module. Imports/dependencies visible in the file are `import os`, `import lldb`, `import lldbsuite.test.lldbplatformutil as lldbplatformutil`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import TestBase`, `from lldbsuite.test import lldbutil`. Decorators and gates include No decorators are used.. Test methods covered here are `test_replace_all_frames`, `test_prepend_frames`, `test_append_frames`, `test_scripted_frame_thread_member`, `test_scripted_frame_objects`, `test_applies_to_thread`, `test_remove_frame_provider_by_id`, `test_circular_dependency_fix`, `test_python_source_frames`, `test_valid_pc_no_module_frames`, `test_chained_frame_providers`, `test_get_values`. Command strings referenced include `command script import`, `Test that ScriptedFrame.thread is correctly set via GetThreadByID.

        This is a regression test for a bug where ScriptedFrame.__init__ used
        GetThreadByIndexID(tid) instead of GetThreadByID(tid). Since thread ID
        and index ID differ, the wrong API would produce an invalid thread.`, `ScriptedFrame.thread should be valid`, `ScriptedFrame.thread ID should match: expected {expected_tid:#x}`, `Should have 5 custom scripted frames`, `custom_scripted_frame_0`, `custom_scripted_frame_2`, `Test that applies_to_thread filters which threads get the provider.`, `Should have at least 2 threads at breakpoint`, `Thread with ID {thread_id} should not be affected by provider`, `Thread with ID {thread_id} should have its original PC`, `Should have found a thread with ID 1 to test filtering`.

## Control Flow
Tests build the multi-threaded fixture, stop at known breakpoints, import Python providers, register providers with arguments, then inspect stack counts, PCs, function names, synthetic flags, thread applicability, events, and lifecycle behavior.

## Dependencies
Dependencies are limited to modules imported in the file plus sibling fixture files referenced by build or script-import paths. The observed imports are `import os`, `import lldb`, `import lldbsuite.test.lldbplatformutil as lldbplatformutil`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import TestBase`, `from lldbsuite.test import lldbutil`.

## Integration Points
This is the primary test surface for LLDB's scripted frame provider plugin bridge, stack presentation, thread filtering, and Python provider lifetime semantics.

## Risks
Risks center on platform/architecture gating, asynchronous stop-state assumptions, brittle command-output text, and fixture drift between the test driver and compiled or YAML inputs.

## Test and Build Signals
Signals are the LLDB API test itself, successful fixture build where `self.build()` is used, expected decorator skips/failures, and assertion coverage over process state or command output.
