# Research: sources/llvm-project/lldb/test/API/commands/expression/expr-from-non-zero-frame/TestExprFromNonZeroFrame.py

## Purpose
Tests that we can use SBFrame::EvaluateExpression on a frame that we're not stopped in, even if thread-plans run as part of parsing the expression (e.g., when running static initializers). It defines `ExprFromNonZeroFrame` and exercises `test`.

## Important APIs/Data Structures
- `class ExprFromNonZeroFrame(TestBase)`
- `method test()`
- `lldb.SBFileSpec`
- `lldbutil.run_to_source_breakpoint`
- `NO_DEBUG_INFO_TESTCASE flag`

## Control Flow
The test flow builds the local fixture, then runs to a source breakpoint, then creates or validates breakpoints, then evaluates expressions and checks result types, values, or diagnostics.

## Dependencies
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `decorator @skipIfWindows`

## Integration Points
This report only uses listed sources. Within the listed subset, the closest integration files are `Makefile`, `main.c`. The module depends on the LLDB test harness to map `self.build()`, `createTestTarget()`, `expect*`, and `lldbutil` calls onto the local fixture executable.

## Risks
- Decorator conditions encode platform, compiler, runtime, or expected-failure assumptions; weakening them can turn known unsupported configurations into noisy failures.
- Process-control tests can be flaky when signals, forks, threads, or stop reasons differ across targets.

## Test and Build Signals
test methods: test. LLDB command strings include `Tests that we can use SBFrame::EvaluateExpression on a frame that we're not stopped in, even if thread-plans run as part of parsing the expression (e.g., when running static initializers).`, `self.build() (_, _, thread, _) = lldbutil.run_to_source_breakpoint( self,`, `) ) frame = thread.GetFrameAtIndex(1) # Using a function pointer inside the expression ensures we # emit a ptrauth static initializer on arm64e into the JITted # expression. The thread-plan that runs for this static # initializer should save/restore the current execution context # frame (which in this test is frame #1). result = frame.EvaluateExpression(`. assertion signal comes from `self.expect`, `expect_expr`, and `assert*` checks embedded in the test body. marked as not requiring debug info.

## Source Notes
- Lines: 33; bytes: 1218.
