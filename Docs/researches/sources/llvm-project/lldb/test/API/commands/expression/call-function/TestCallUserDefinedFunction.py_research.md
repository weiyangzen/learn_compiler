# Research: sources/llvm-project/lldb/test/API/commands/expression/call-function/TestCallUserDefinedFunction.py

## Purpose
Test calling user defined functions using expression evaluation. Note: LLDBs current first choice of evaluating functions is using the IR interpreter, which is only supported on Hexagon. Otherwise JIT is used for the evaluation. It defines `ExprCommandCallUserDefinedFunction` and exercises `test`.

## Important APIs/Data Structures
- `class ExprCommandCallUserDefinedFunction(TestBase)`
- `method test()`
- `lldb.SBFileSpec`
- `lldbutil.run_to_source_breakpoint`

## Control Flow
The test flow builds the local fixture, then runs to a source breakpoint, then creates or validates breakpoints, then evaluates expressions and checks result types, values, or diagnostics.

## Dependencies
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `decorator @skipIfWasm`

## Integration Points
This report only uses listed sources. Within the listed subset, the closest integration files are `Makefile`, `TestCallBuiltinFunction.py`, `TestCallStdStringFunction.py`, `TestCallStopAndContinue.py`, `main.cpp`. The module depends on the LLDB test harness to map `self.build()`, `createTestTarget()`, `expect*`, and `lldbutil` calls onto the local fixture executable.

## Risks
- Decorator conditions encode platform, compiler, runtime, or expected-failure assumptions; weakening them can turn known unsupported configurations into noisy failures.

## Test and Build Signals
test methods: test. LLDB command strings include `Test calling user defined functions using expression evaluation. Note: LLDBs current first choice of evaluating functions is using the IR interpreter, which is only supported on Hexagon. Otherwise JIT is used for the evaluation.`, `import lldb from lldbsuite.test.decorators import * from lldbsuite.test.lldbtest import * from lldbsuite.test import lldbutil @skipIfWasm # no expression evaluation class ExprCommandCallUserDefinedFunction(TestBase): def test(self):`, `self.build() lldbutil.run_to_source_breakpoint( self,`, `) ) # Test recursive function call. self.expect_expr(`, `) # Test function with more than one parameter self.expect_expr(`, `) # Test nesting function calls in function parameters self.expect_expr(`. assertion signal comes from `self.expect`, `expect_expr`, and `assert*` checks embedded in the test body.

## Source Notes
- Lines: 46; bytes: 1541.
