# Research: sources/llvm-project/lldb/test/API/sanity/TestSettingSkipping.py

## Purpose
- Carries the LLDB API test described by its module docstring: "This is a sanity check that verifies that test can be skipped based on settings."

## Important APIs/Data Structures
- `SettingSkipSanityTestCase` derives from `TestBase` and defines test entry points `testSkip`, `testNoSKip`, `testXFAIL`, `testNotXFAIL`, `testNotExisting`.
- Important API calls and harness hooks seen in the file include `expectedFailureAll`.
- Decorators constrain execution or expected outcomes: `skipIf(py_version=('>=', CURRENT_PYTHON_VERSION))`, `skipIf(py_version=('<', CURRENT_PYTHON_VERSION))`, `expectedFailureAll(py_version=('>=', CURRENT_PYTHON_VERSION))`, `expectedFailureAll(py_version=('<', CURRENT_PYTHON_VERSION))`, `skipIf(setting=('target.i-made-this-one-up', 'true'))`.

## Control Flow
- The LLDB test runner instantiates the `TestBase`/DAP-derived class, applies skip/xfail decorators, runs any `setUp` helper, builds the local fixture, then executes each `test_*` method as an independent scenario.
- Some checks route through LLDB command interpreter text commands, so command success and emitted output are part of the control path.

## Dependencies
- Imports: `lldb`, `from lldbsuite.test.lldbtest`, `from lldbsuite.test.decorators`.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/sanity` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with LLDB public Python APIs (`SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`, `SBBreakpoint`, `SBWatchpoint`, or related handles as used by the calls above).

## Risks
- Platform decorators indicate known portability boundaries; removing or changing them can expose unsupported OS, architecture, debug-info, or runtime behavior.

## Test and Build Signals
- Test runner signal is the listed `test_*` methods: `testSkip`, `testNoSKip`, `testXFAIL`, `testNotXFAIL`, `testNotExisting`.
- Assertions look for scenario-specific strings or state such as `target.i-made-this-one-up`.
