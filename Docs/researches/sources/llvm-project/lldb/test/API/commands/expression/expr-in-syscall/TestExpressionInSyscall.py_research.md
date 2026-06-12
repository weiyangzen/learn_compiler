# Research: sources/llvm-project/lldb/test/API/commands/expression/expr-in-syscall/TestExpressionInSyscall.py

## Purpose
Test that we are able to evaluate expressions when the inferior is blocked in a syscall It defines `ExprSyscallTestCase` and exercises `test_setpgid`.

## Important APIs/Data Structures
- `class ExprSyscallTestCase(TestBase)`
- `method test_setpgid()`
- `lldb.SBError`
- `lldb.SBEvent`
- `lldb.SBListener`
- `lldb.SBProcess.GetStateFromEvent`
- `lldb.eStateExited`
- `lldb.eStateRunning`
- `lldb.eStateStopped`

## Control Flow
The test flow builds the local fixture, then evaluates expressions and checks result types, values, or diagnostics.

## Dependencies
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `decorator @expectedFailureNetBSD`

## Integration Points
This report only uses listed sources. Within the listed subset, the closest integration files are `Makefile`, `main.cpp`. The module depends on the LLDB test harness to map `self.build()`, `createTestTarget()`, `expect*`, and `lldbutil` calls onto the local fixture executable.

## Risks
- Decorator conditions encode platform, compiler, runtime, or expected-failure assumptions; weakening them can turn known unsupported configurations into noisy failures.
- Process-control tests can be flaky when signals, forks, threads, or stop reasons differ across targets.

## Test and Build Signals
test methods: test_setpgid. LLDB command strings include `Test that we are able to evaluate expressions when the inferior is blocked in a syscall`, `import lldb from lldbsuite.test.decorators import * from lldbsuite.test.lldbtest import * from lldbsuite.test import lldbutil class ExprSyscallTestCase(TestBase): @expectedFailureNetBSD def test_setpgid(self): self.build() # Create a target by the debugger. target = self.createTestTarget() listener = lldb.SBListener(`, `) # launch the inferior and don't wait for it to stop self.dbg.SetAsync(True) error = lldb.SBError() flags = target.GetLaunchInfo().GetLaunchFlags() process = target.Launch( listener, None, # argv None, # envp None, # stdin_path None, # stdout_path None, # stderr_path None, # working directory flags, # launch flags False, # Stop at entry error, ) # error self.assertTrue(process and process.IsValid(), PROCESS_IS_VALID) event = lldb.SBEvent() # Give the child enough time to reach the syscall, # while clearing out all the pending events. # The last WaitForEvent call will time out after 2 seconds. while listener.WaitForEvent(2, event): pass # now the process should be running (blocked in the syscall) self.assertEqual(process.GetState(), lldb.eStateRunning,`, `) # send the process a signal process.SendAsyncInterrupt() while listener.WaitForEvent(2, event): pass # as a result the process should stop # in all likelihood we have stopped in the middle of the sleep() # syscall self.assertEqual(process.GetState(), lldb.eStateStopped, PROCESS_STOPPED) thread = process.GetSelectedThread() # try evaluating a couple of expressions in this state self.expect_expr(`, `) self.expect_expr(f`. assertion signal comes from `self.expect`, `expect_expr`, and `assert*` checks embedded in the test body.

## Source Notes
- Lines: 80; bytes: 2675.
