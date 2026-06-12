# Research: sources/llvm-project/lldb/test/API/functionalities/process_save_core_minidump/TestProcessSaveCoreMinidumpYaml.py

## Purpose
Validates minidump save-core region clipping and range selection using a YAML-authored minidump fixture instead of a live inferior.

## Important APIs and Data Structures
`AddressRange` models expected ranges; helper methods convert YAML to a process, request custom save-core regions, reload the result, and verify which memory subranges are preserved. Imports/dependencies visible in the file are `import os`, `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`. Decorators and gates include `@skipIfWindows`. Test methods covered here are `test_saving_sub_memory_range`, `test_saving_super_memory_range`, `test_region_that_goes_out_of_bounds`, `test_region_that_starts_out_of_bounds`, `test_region_spans_multiple_regions`, `test_region_spans_multiple_regions_with_one_subrange`.

## Control Flow
Each test starts from `minidump_mem64.yaml`, asks LLDB to save selected subranges/superranges/out-of-bounds spans, then reloads the generated minidump and checks memory availability at expected boundaries.

## Dependencies
Dependencies are limited to modules imported in the file plus sibling fixture files referenced by build or script-import paths. The observed imports are `import os`, `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`.

## Integration Points
The test connects YAML minidump fixtures, custom `process save-core` region options, and the minidump reader/writer boundary logic.

## Risks
Risks center on platform/architecture gating, asynchronous stop-state assumptions, brittle command-output text, and fixture drift between the test driver and compiled or YAML inputs.

## Test and Build Signals
Signals are the LLDB API test itself, successful fixture build where `self.build()` is used, expected decorator skips/failures, and assertion coverage over process state or command output.
