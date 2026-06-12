# Research: sources/llvm-project/lldb/test/API/commands/expression/formatters/TestFormatters.py

## Purpose
Test using LLDB data formatters with frozen objects coming from the expression parser. It defines `ExprFormattersTestCase` and exercises `test`.

## Important APIs/Data Structures
- `class ExprFormattersTestCase(TestBase)`
- `method setUp()`
- `method test()`
- `lldb.SBError`
- `lldbutil.run_break_set_by_file_and_line`

## Control Flow
The test flow builds the local fixture, then evaluates expressions and checks result types, values, or diagnostics.

## Dependencies
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `decorator @skipIfWasm`
- `decorator @skipIfTargetAndroid()`
- `decorator @expectedFailureAndroid("llvm.org/pr24691")`

## Integration Points
This report only uses listed sources. Within the listed subset, the closest integration files are `Makefile`, `foosynth.py`, `formatters.py`, `main.cpp`. The module depends on the LLDB test harness to map `self.build()`, `createTestTarget()`, `expect*`, and `lldbutil` calls onto the local fixture executable.

## Risks
- Decorator conditions encode platform, compiler, runtime, or expected-failure assumptions; weakening them can turn known unsupported configurations into noisy failures.
- Process-control tests can be flaky when signals, forks, threads, or stop reasons differ across targets.

## Test and Build Signals
test methods: test. LLDB command strings include `Test using LLDB data formatters with frozen objects coming from the expression parser.`, `import lldb from lldbsuite.test.decorators import * from lldbsuite.test.lldbtest import * from lldbsuite.test import lldbutil @skipIfWasm # no expression evaluation class ExprFormattersTestCase(TestBase): def setUp(self): # Call super's setUp(). TestBase.setUp(self) # Find the line number to break for main.cpp. self.line = line_number(`, `Test expr + formatters for good interoperability.`, `type summary clear`, `expression --show-types -- *(new_foo(47))`, `type summary add -F formatters.foo_SummaryProvider3 foo`. assertion signal comes from `self.expect`, `expect_expr`, and `assert*` checks embedded in the test body.

## Source Notes
- Lines: 256; bytes: 9160.
