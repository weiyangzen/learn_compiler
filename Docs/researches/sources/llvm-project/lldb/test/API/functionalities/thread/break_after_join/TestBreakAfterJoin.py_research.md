# Research: sources/llvm-project/lldb/test/API/functionalities/thread/break_after_join/TestBreakAfterJoin.py

## Purpose
LLDB API test module for the `thread / break_after_join` scenario. It drives the debugger through the lldbsuite harness and records the expected user-visible behavior for this feature.

## Important APIs/Data Structures
- Classes: `BreakpointAfterJoinTestCase`
- Test entry points: `test`
- LLDB Python API symbols used: `lldb.eStateExited`
- Harness checks include: `expect`, `assertGreaterEqual`, `assertTrue`, `assertEqual`

## Control Flow
- The lldbsuite runner discovers the `test*` methods, applies decorators, builds or prepares the target, then executes LLDB commands/API calls before checking assertions.
- Important `runCmd` paths include: `file `; `run`; `continue`; `thread list`; `process status`.

## Dependencies
- Imports: `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`
- Decorators/conditions: `@skipIfTargetDoesNotSupportThreads()`, `@expectedFailureAll`, `@expectedFailureNetBSD`

## Integration Points
- Integrated by lldbsuite test discovery as an API test file.
- Coordinates with same-directory build inputs, scripted helper modules, or fixture programs named in commands and file specs.

## Risks
- Thread timing and selected-thread state can make failures order-dependent.
- Platform/compiler skip and expected-failure decorators document known portability limits.

## Test and Build Signals
- Passing signal is completion of: `test`
- Assertions and `expect` checks provide the primary validation signal.
- Uses the lldbsuite build step before exercising LLDB behavior.
