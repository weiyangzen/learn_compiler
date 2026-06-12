# Research: sources/llvm-project/lldb/test/API/commands/expression/dont_allow_jit/TestAllowJIT.py

## Purpose
Test that --allow-jit=false does disallow JITting: It defines `TestAllowJIT` and exercises `test_allow_jit_expr_command`, `test_allow_jit_options`, `test_allow_jit_with_top_level`.

## Important APIs/Data Structures
- `class TestAllowJIT(TestBase)`
- `method test_allow_jit_expr_command()`
- `method test_allow_jit_options()`
- `method expr_cmd_test()`
- `method expr_options_test()`
- `method test_allow_jit_with_top_level()`
- `lldb.SBExpressionOptions`
- `lldb.SBFileSpec`
- `lldbutil.run_to_source_breakpoint`
- `NO_DEBUG_INFO_TESTCASE flag`

## Control Flow
The test flow builds the local fixture, then runs to a source breakpoint, then creates or validates breakpoints, then evaluates expressions and checks result types, values, or diagnostics.

## Dependencies
- `import lldb`
- `import lldbsuite.test.lldbutil as lldbutil`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test.decorators import *`

## Integration Points
This report only uses listed sources. Within the listed subset, the closest integration files are `Makefile`, `main.c`. The module depends on the LLDB test harness to map `self.build()`, `createTestTarget()`, `expect*`, and `lldbutil` calls onto the local fixture executable.

## Risks
- Process-control tests can be flaky when signals, forks, threads, or stop reasons differ across targets.

## Test and Build Signals
test methods: test_allow_jit_expr_command, test_allow_jit_options, test_allow_jit_with_top_level. LLDB command strings include `import lldb import lldbsuite.test.lldbutil as lldbutil from lldbsuite.test.lldbtest import * from lldbsuite.test.decorators import * class TestAllowJIT(TestBase): # If your test case doesn't stress debug info, then # set this to true. That way it won't be run once for # each debug info format. NO_DEBUG_INFO_TESTCASE = True def test_allow_jit_expr_command(self):`, `) self.expr_cmd_test() def test_allow_jit_options(self):`, `) self.expr_options_test() def expr_cmd_test(self): (target, process, thread, bkpt) = lldbutil.run_to_source_breakpoint( self,`, `, self.main_source_file ) frame = thread.GetFrameAtIndex(0) # First make sure we can call the function with interp = self.dbg.GetCommandInterpreter() self.expect(`, `expr --allow-jit 0 -- call_me(10)`, `Can't evaluate the expression without a running target`. assertion signal comes from `self.expect`, `expect_expr`, and `assert*` checks embedded in the test body. marked as not requiring debug info.

## Source Notes
- Lines: 107; bytes: 4103.
