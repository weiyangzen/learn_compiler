# Research: sources/llvm-project/lldb/test/API/functionalities/target-new-solib-notifications/TestModuleLoadedNotifys.py

## Purpose
LLDB API test module for the `target-new-solib-notifications` scenario. It drives the debugger through the lldbsuite harness and records the expected user-visible behavior for this feature.

## Important APIs/Data Structures
- Classes: `ModuleLoadedNotifysTestCase`
- Test entry points: `test_launch_notifications`
- LLDB Python API symbols used: `lldb.remote_platform`, `lldb.SBTarget`, `lldb.SBEvent`, `lldb.SBError`, `lldb.eStateStopped`, `lldb.SBFileSpec`
- Harness checks include: `assertTrue`, `assertEqual`, `assertNotIn`, `assertLessEqual`

## Control Flow
- The lldbsuite runner discovers the `test*` methods, applies decorators, builds or prepares the target, then executes LLDB commands/API calls before checking assertions.

## Dependencies
- Imports: `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`
- Decorators/conditions: `@skipIfTargetDoesNotSupportSharedLibraries()`, `@skipUnlessPlatform(["linux"] + lldbplatformutil.getDarwinOSTriples())`

## Integration Points
- Integrated by lldbsuite test discovery as an API test file.
- Coordinates with same-directory build inputs, scripted helper modules, or fixture programs named in commands and file specs.

## Risks
- Platform/compiler skip and expected-failure decorators document known portability limits.

## Test and Build Signals
- Passing signal is completion of: `test_launch_notifications`
- Assertions and `expect` checks provide the primary validation signal.
- Uses the lldbsuite build step before exercising LLDB behavior.
