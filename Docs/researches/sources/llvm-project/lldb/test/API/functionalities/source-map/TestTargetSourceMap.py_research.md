# Research: sources/llvm-project/lldb/test/API/functionalities/source-map/TestTargetSourceMap.py

## Purpose
LLDB API test module for the `source-map` scenario. It drives the debugger through the lldbsuite harness and records the expected user-visible behavior for this feature.

## Important APIs/Data Structures
- Classes: `TestTargetSourceMap`
- Test entry points: `test_source_map_via_setting_api`, `test_source_map`
- LLDB Python API symbols used: `lldb.SBStream`, `lldb.SBCommandReturnObject`
- Harness checks include: `assertEqual`, `assertTrue`, `assertNotEqual`, `assertIn`, `expect`

## Control Flow
- The lldbsuite runner discovers the `test*` methods, applies decorators, builds or prepares the target, then executes LLDB commands/API calls before checking assertions.
- Important `runCmd` paths include: `settings remove target.source-map 0`; `settings remove target.source-map 1`; `settings clear target.source-map`.

## Dependencies
- Imports: `import lldb`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test.decorators import *`, `import json`, `import os`
- Decorators/conditions: `@no_debug_info_test`

## Integration Points
- Integrated by lldbsuite test discovery as an API test file.
- Coordinates with same-directory build inputs, scripted helper modules, or fixture programs named in commands and file specs.

## Risks
- The main risk is drift between expected LLDB output and current formatter/API behavior.

## Test and Build Signals
- Passing signal is completion of: `test_source_map_via_setting_api`, `test_source_map`
- Assertions and `expect` checks provide the primary validation signal.
