# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/data-formatter-synth/TestDataFormatterSynth.py

## Purpose
This Python file is an LLDB API test for `data-formatter/data-formatter-synth`. It builds or loads the local fixture, drives LLDB commands/API calls, and asserts debugger-visible formatting or behavior at controlled stop points.
It has 207 lines and sits beside these listed files: `TestDataFormatterSynth.py, main.cpp`.

## Important APIs and Data Structures
- Imports: `from lldbsuite.test.lldbtest import *`, `lldb`, `lldbsuite.test.lldbutil`
- Class `SynthDataFormatterTestCase` derives from `TestBase` and defines `setUp, test_with_run_command`.
- Functions/methods observed: `setUp(self)`, `test_with_run_command(self)`, `cleanup()`
- LLDB/test APIs used include `self.runCmd`, `lldbutil.run_break_set_by_file_and_line`, `self.expect`

## Control Flow
- Test entry points are `test_with_run_command`.
- Command-driven flow includes `run`; `type filter add BagOfInts --child x --child z`; `type summary add BagOfInts --summary-string "y=${var.y}"`; `type summary add BagOfInts --summary-string "x=${var.x}" -e`; `type summary add BagOfInts --python-script "return 'x=%s' % valobj.GetChildMemberWithName('x').GetValue()" -e`; `type filter delete BagOfInts`; `type filter add BagOfBags --child x.y --child y.z`; `type filter add BagOfBags --child x.y --child "y->z"`; `type filter add BagOfBags --child x.y --child "y->z[1-2]"`; `type filter add BagOfBags --child x.y --child "y->y[0-0]"`; `type format add "int:1" -f bool`; `type summary add -c BagOfBags`; ....
- Assertions are centered on `self.expect` calls for `thread list`; `frame variable int_bag`; `frame variable int_bag --synthetic-type false --no-summary-depth=1`; `frame variable int_bag --raw-output`; `frame variable int_bag --no-summary-depth=1`; `frame variable bag_bag`; `frame variable bag_bag --show-types`; `frame variable plenty_of_stuff`; `frame variable plenty_of_stuff --synthetic-type no`; `frame variable plenty_of_stuff --flat`; ....

## Dependencies
- Python imports establish dependencies on `from lldbsuite.test.lldbtest import *`, `lldb`, `lldbsuite.test.lldbutil`.
- Runtime behavior depends on the LLDB Python API and LLDB test-suite helpers being available in the test environment.
- References listed sibling `main.cpp` directly or by module name.

## Integration Points
- Integrated through the LLDB API test runner, which discovers `TestBase` subclasses and their `test*` methods.
- Calls the test harness build path before creating a target or launching the inferior.
- Exercises LLDB `type summary`, `type synth`, `type filter`, or `type format` command integration with the formatter subsystem.

## Risks
- Assertions are sensitive to LLDB command output wording, formatter category state, and target language defaults.

## Test and Build Signals
- Discovered test methods: `test_with_run_command`.
- Representative LLDB commands asserted or executed: `run`; `type filter add BagOfInts --child x --child z`; `type summary add BagOfInts --summary-string "y=${var.y}"`; `type summary add BagOfInts --summary-string "x=${var.x}" -e`; `type summary add BagOfInts --python-script "return 'x=%s' % valobj.GetChildMemberWithName('x').Ge...`; `type filter delete BagOfInts`; `type filter add BagOfBags --child x.y --child y.z`; `type filter add BagOfBags --child x.y --child "y->z"`; `type filter add BagOfBags --child x.y --child "y->z[1-2]"`; `type filter add BagOfBags --child x.y --child "y->y[0-0]"`; ....
