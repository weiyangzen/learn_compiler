# Research: sources/llvm-project/lldb/test/API/commands/expression/call-function/TestCallStopAndContinue.py

## Purpose
Test calling a function, stopping in the call, continue and gather the result on stop. It defines `ExprCommandCallStopContinueTestCase` and exercises `test`.

## Important APIs/Data Structures
- `class ExprCommandCallStopContinueTestCase(TestBase)`
- `method setUp()`
- `method test()`
- `lldb.SBFileSpec`
- `lldbutil.run_break_set_by_file_and_line`
- `lldbutil.run_to_source_breakpoint`

## Control Flow
The test flow builds the local fixture, then runs to a source breakpoint, then creates or validates breakpoints, then evaluates expressions and checks result types, values, or diagnostics, then continues execution after stops to verify process state.

## Dependencies
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `decorator @skipIfWasm`

## Integration Points
This report only uses listed sources. Within the listed subset, the closest integration files are `Makefile`, `TestCallBuiltinFunction.py`, `TestCallStdStringFunction.py`, `TestCallUserDefinedFunction.py`, `main.cpp`. The module depends on the LLDB test harness to map `self.build()`, `createTestTarget()`, `expect*`, and `lldbutil` calls onto the local fixture executable.

## Risks
- Decorator conditions encode platform, compiler, runtime, or expected-failure assumptions; weakening them can turn known unsupported configurations into noisy failures.
- Process-control tests can be flaky when signals, forks, threads, or stop reasons differ across targets.

## Test and Build Signals
test methods: test. LLDB command strings include `import lldb from lldbsuite.test.decorators import * from lldbsuite.test.lldbtest import * from lldbsuite.test import lldbutil @skipIfWasm # no expression evaluation class ExprCommandCallStopContinueTestCase(TestBase): def setUp(self): # Call super's setUp(). TestBase.setUp(self) # Find the line number to break for main.c. def test(self):`, `self.build() lldbutil.run_to_source_breakpoint( self,`, `expr -i false -- returnsFive()`, `Expression execution hit a breakpoint: breakpoint`, `thread list`, `stop reason = User Expression thread plan`. assertion signal comes from `self.expect`, `expect_expr`, and `assert*` checks embedded in the test body.

## Source Notes
- Lines: 47; bytes: 1368.
