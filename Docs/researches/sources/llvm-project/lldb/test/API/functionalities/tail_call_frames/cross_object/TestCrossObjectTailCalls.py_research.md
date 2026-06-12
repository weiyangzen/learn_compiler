# Research: sources/llvm-project/lldb/test/API/functionalities/tail_call_frames/cross_object/TestCrossObjectTailCalls.py

## Purpose
LLDB API test module for the `tail_call_frames / cross_object` scenario. It drives the debugger through the lldbsuite harness and records the expected user-visible behavior for this feature.

## Important APIs/Data Structures
- Classes: `TestCrossObjectTailCalls`
- Test entry points: `test_cross_object_tail_calls`
- LLDB Python API symbols used: `lldb.eStopReasonBreakpoint`, `lldb.log`
- Harness checks include: `assertTrue`, `assertIn`, `assertEqual`

## Control Flow
- The lldbsuite runner discovers the `test*` methods, applies decorators, builds or prepares the target, then executes LLDB commands/API calls before checking assertions.
- Important `runCmd` paths include: `log enable -f /tmp/lldb.log lldb step`; `bt`.

## Dependencies
- Imports: `import lldb`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`, `from lldbsuite.test import lldbutil`
- Decorators/conditions: `@skipIf(compiler="clang", compiler_version=["<", "22.0"])`, `@skipIf(dwarf_version=["<", "4"])`, `@expectedFailureAll(oslist=["windows"], bugnumber="llvm.org/pr26265")`

## Integration Points
- Integrated by lldbsuite test discovery as an API test file.
- Coordinates with same-directory build inputs, scripted helper modules, or fixture programs named in commands and file specs.

## Risks
- Thread timing and selected-thread state can make failures order-dependent.
- Platform/compiler skip and expected-failure decorators document known portability limits.
- Tail-call frame expectations depend on optimized debug info and artificial-frame metadata.

## Test and Build Signals
- Passing signal is completion of: `test_cross_object_tail_calls`
- Assertions and `expect` checks provide the primary validation signal.
- Uses the lldbsuite build step before exercising LLDB behavior.
