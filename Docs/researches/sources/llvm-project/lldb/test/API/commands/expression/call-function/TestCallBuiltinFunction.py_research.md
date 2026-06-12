# Research: sources/llvm-project/lldb/test/API/commands/expression/call-function/TestCallBuiltinFunction.py

## Purpose
Tests calling builtin functions using expression evaluation. It defines `ExprCommandCallBuiltinFunction` and exercises `test`.

## Important APIs/Data Structures
- `class ExprCommandCallBuiltinFunction(TestBase)`
- `method test()`
- `NO_DEBUG_INFO_TESTCASE flag`

## Control Flow
The test flow builds the local fixture, then evaluates expressions and checks result types, values, or diagnostics.

## Dependencies
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`

## Integration Points
This report only uses listed sources. Within the listed subset, the closest integration files are `Makefile`, `TestCallStdStringFunction.py`, `TestCallStopAndContinue.py`, `TestCallUserDefinedFunction.py`, `main.cpp`. The module depends on the LLDB test harness to map `self.build()`, `createTestTarget()`, `expect*`, and `lldbutil` calls onto the local fixture executable.

## Risks
- The main risk is false confidence from matching only one compiler/debug-info/runtime shape when expression evaluation behavior varies by target.

## Test and Build Signals
test methods: test. LLDB command strings include `Tests calling builtin functions using expression evaluation.`, `import lldb from lldbsuite.test.decorators import * from lldbsuite.test.lldbtest import * from lldbsuite.test import lldbutil class ExprCommandCallBuiltinFunction(TestBase): # Builtins are expanded by Clang, so debug info shouldn't matter. NO_DEBUG_INFO_TESTCASE = True def test(self): self.build() target = self.createTestTarget() self.expect_expr(`, `) self.expect_expr(`. assertion signal comes from `self.expect`, `expect_expr`, and `assert*` checks embedded in the test body. marked as not requiring debug info.

## Source Notes
- Lines: 26; bytes: 724.
