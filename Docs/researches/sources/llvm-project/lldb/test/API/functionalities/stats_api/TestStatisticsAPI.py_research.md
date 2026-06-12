# Research: sources/llvm-project/lldb/test/API/functionalities/stats_api/TestStatisticsAPI.py

## Purpose
LLDB API test module for the `stats_api` scenario. It drives the debugger through the lldbsuite harness and records the expected user-visible behavior for this feature.

## Important APIs/Data Structures
- Classes: `TestStatsAPI`
- Test entry points: `test_stats_api`, `test_command_stats_api`, `test_command_stats_force`, `test_core_load_time`, `test_command_stats_coredump`
- LLDB Python API symbols used: `lldb.SBFileSpec`, `lldb.SBStream`, `lldb.SBStatisticsOptions`, `lldb.SBCommandReturnObject`
- Harness checks include: `assertFalse`, `assertTrue`, `assertIn`, `assertNotIn`, `assertEqual`

## Control Flow
- The lldbsuite runner discovers the `test*` methods, applies decorators, builds or prepares the target, then executes LLDB commands/API calls before checking assertions.
- Important `runCmd` paths include: `settings set symbols.load-on-demand true`.

## Dependencies
- Imports: `import json`, `import os`, `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`
- Decorators/conditions: `@add_test_categories(["dwo"])`

## Integration Points
- Integrated by lldbsuite test discovery as an API test file.
- Coordinates with same-directory build inputs, scripted helper modules, or fixture programs named in commands and file specs.

## Risks
- Thread timing and selected-thread state can make failures order-dependent.

## Test and Build Signals
- Passing signal is completion of: `test_stats_api`, `test_command_stats_api`, `test_command_stats_force`, `test_core_load_time`, `test_command_stats_coredump`
- Assertions and `expect` checks provide the primary validation signal.
- Uses the lldbsuite build step before exercising LLDB behavior.
