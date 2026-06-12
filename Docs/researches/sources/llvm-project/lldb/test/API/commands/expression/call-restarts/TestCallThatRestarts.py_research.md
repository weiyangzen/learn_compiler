# Research: sources/llvm-project/lldb/test/API/commands/expression/call-restarts/TestCallThatRestarts.py

## Purpose
Test calling a function that hits a signal set to auto-restart, make sure the call completes. It defines `ExprCommandThatRestartsTestCase` and exercises `test`.

## Important APIs/Data Structures
- `class ExprCommandThatRestartsTestCase(TestBase)`
- `method setUp()`
- `method test()`
- `method check_after_call()`
- `method call_function()`
- `lldb.SBExpressionOptions`
- `lldb.SBFileSpec`
- `lldbutil.run_to_source_breakpoint`
- `NO_DEBUG_INFO_TESTCASE flag`

## Control Flow
The test flow builds the local fixture, then runs to a source breakpoint, then creates or validates breakpoints, then evaluates expressions and checks result types, values, or diagnostics, then continues execution after stops to verify process state.

## Dependencies
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `decorator @skipIfNoSignals`
- `decorator @skipIfDarwin`
- `decorator @skipIfWindows`
- `decorator @expectedFlakeyAndroid(bugnumber="llvm.org/pr19246")`
- `decorator @expectedFlakeyNetBSD`

## Integration Points
This report only uses listed sources. Within the listed subset, the closest integration files are `Makefile`, `lotta-signals.c`. The module depends on the LLDB test harness to map `self.build()`, `createTestTarget()`, `expect*`, and `lldbutil` calls onto the local fixture executable.

## Risks
- Decorator conditions encode platform, compiler, runtime, or expected-failure assumptions; weakening them can turn known unsupported configurations into noisy failures.
- Process-control tests can be flaky when signals, forks, threads, or stop reasons differ across targets.

## Test and Build Signals
test methods: test. LLDB command strings include `% (num_sigchld), ) self.start_sigchld_no = after_call # Check that we are back where we were before: frame = self.thread.GetFrameAtIndex(0) self.assertEqual( self.orig_frame_pc, frame.GetPC(),`, `) def call_function(self): (target, process, self.thread, bkpt) = lldbutil.run_to_source_breakpoint( self,`, `process handle SIGCHLD -s 0 -p 1 -n 0`, `) options = lldb.SBExpressionOptions() # processing 30 signals takes a while, increase the expression timeout # a bit options.SetTimeoutInMicroSeconds(3000000) # 3s options.SetUnwindOnError(True) frame = self.thread.GetFrameAtIndex(0) # Store away the PC to check that the functions unwind to the right # place after calls self.orig_frame_pc = frame.GetPC() num_sigchld = 30 value = frame.EvaluateExpression(`, `% (num_sigchld), options) self.assertTrue(value.IsValid()) self.assertSuccess(value.GetError()) self.assertEqual(value.GetValueAsSigned(-1), num_sigchld) self.check_after_call(num_sigchld) # Okay, now try with a breakpoint in the called code in the case where # we are ignoring breakpoint hits. handler_bkpt = target.BreakpointCreateBySourceRegex(`, `process handle SIGCHLD -s 0 -p 1 -n 1`. assertion signal comes from `self.expect`, `expect_expr`, and `assert*` checks embedded in the test body. marked as not requiring debug info.

## Source Notes
- Lines: 142; bytes: 5315.
