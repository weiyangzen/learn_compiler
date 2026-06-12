# Research: sources/llvm-project/lldb/test/API/test_utils/TestDecorators.py

## Purpose
- Contains LLDB test case code for `TestDecorators`, organized around `TestDecoratorsNoDebugInfoClass`, `TestDecorators`.

## Important APIs/Data Structures
- `TestDecoratorsNoDebugInfoClass` derives from `TestBase` and defines test entry points `test_decorator_xfail`, `test_decorator_xfail_bare_decorator`, `test_decorator_xfail_decorator_empty_args`, `test_add_test_categories`, `test_xfail_empty`, `test_xfail_regexp`, `test_xfail_no_match`, `test_xfail_condition_true` among others.
- `TestDecorators` derives from `TestBase` and defines test entry points `test_decorator_xfail`, `test_decorator_skip`, `test_decorator_xfail2`, `test_decorator_xfail3`, `test_add_test_categories`, `test_decorator_xfail_all`, `test_decorator_skip2`, `test_xfail_empty` among others.
- Important API calls and harness hooks seen in the file include `expectedFailureAll`, `expectedFailureDwarf`, `expectedFailureIf`.
- Decorators constrain execution or expected outcomes: `expectedFailureAll(debug_info='dwarf')`, `expectedFailureDwarf`, `expectedFailureDwarf()`, `add_test_categories(['dwarf'])`, `expectedFailureAll`, `expectedFailureAll(compiler=re.compile('.*'))`, `expectedFailureAll(compiler=no_match(re.compile('.*')))`, `expectedFailureIf(condition=True)`, `expectedFailureIf(condition=False)`, `skipIf(debug_info='dwarf')`.

## Control Flow
- The LLDB test runner instantiates the `TestBase`/DAP-derived class, applies skip/xfail decorators, runs any `setUp` helper, builds the local fixture, then executes each `test_*` method as an independent scenario.
- Some checks route through LLDB command interpreter text commands, so command success and emitted output are part of the control path.

## Dependencies
- Imports: `re`, `from lldbsuite.test.lldbtest`, `from lldbsuite.test.decorators`.
- Normally built by the LLDB test suite from fixtures in `sources/llvm-project/lldb/test/API/test_utils` and shared `Makefile.rules` infrastructure where present.

## Integration Points
- Integrates with LLDB public Python APIs (`SBDebugger`, `SBTarget`, `SBProcess`, `SBThread`, `SBFrame`, `SBValue`, `SBBreakpoint`, `SBWatchpoint`, or related handles as used by the calls above).

## Risks
- Platform decorators indicate known portability boundaries; removing or changing them can expose unsupported OS, architecture, debug-info, or runtime behavior.

## Test and Build Signals
- Test runner signal is the listed `test_*` methods: `test_decorator_xfail`, `test_decorator_xfail_bare_decorator`, `test_decorator_xfail_decorator_empty_args`, `test_add_test_categories`, `test_xfail_empty`, `test_xfail_regexp`, `test_xfail_no_match`, `test_xfail_condition_true`, `test_xfail_condition_false`, `test_decorator_xfail`, `test_decorator_skip`, `test_decorator_xfail2`, ....
- Assertions look for scenario-specific strings or state such as `Test that specifying a debug info category works for a NO_DEBUG_INFO_TESTCASE`, `Test that expectedFailureAll fails for the debug_info variant`, `Test that skipIf skips the debug_info variant`, `Test that add_test_categories limits the kinds of debug info test variants`.
