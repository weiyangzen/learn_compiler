# Research: sources/llvm-project/lldb/test/API/commands/expression/expr-with-fork/TestExprWithFork.py

## Purpose
Test that expressions that call functions which fork can be evaluated successfully. Fork events during expression evaluation are handled by RunThreadPlan, which silently resumes them by default. The stop-on-fork option on EvaluateExpressionOptions can be used to interrupt the expression on fork. It defines `ExprWithForkTestCase` and exercises `test_expr_with_fork`, `test_expr_with_vfork`, `test_expr_with_fork_trap`, `test_expr_with_fork_follow_child`, `test_expr_with_vfork_follow_child`, `test_expr_with_fork_stop_on_fork`, `test_expr_with_fork_stop_on_fork_process_state`, `test_expr_with_vfork_stop_on_fork`, `test_expr_with_vfork_stop_on_fork_process_state`, `test_expr_with_vfork_stop_on_fork_breakpoints_work`, `test_expr_with_fork_stop_on_fork_false`, `test_expr_with_vfork_stop_on_fork_false`, `test_stop_on_fork_default`, `test_stop_on_fork_set_get`, `test_expr_with_fork_stop_on_fork_follow_child`, `test_expr_with_vfork_stop_on_fork_follow_child`, `test_expr_concurrent_fork_other_thread`, `test_expr_concurrent_fork_other_thread_follow_child`.

## Important APIs/Data Structures
- `class ExprWithForkTestCase(TestBase)`
- `method test_expr_with_fork()`
- `method test_expr_with_vfork()`
- `method test_expr_with_fork_trap()`
- `method test_expr_with_fork_follow_child()`
- `method test_expr_with_vfork_follow_child()`
- `method test_expr_with_fork_stop_on_fork()`
- `method test_expr_with_fork_stop_on_fork_process_state()`
- `method test_expr_with_vfork_stop_on_fork()`
- `method test_expr_with_vfork_stop_on_fork_process_state()`
- `method test_expr_with_vfork_stop_on_fork_breakpoints_work()`
- `method test_expr_with_fork_stop_on_fork_false()`
- `method test_expr_with_vfork_stop_on_fork_false()`
- `lldb.SBExpressionOptions`
- `lldb.SBFileSpec`
- `lldb.eStateStopped`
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
- `decorator @add_test_categories(["fork"])`
- `decorator @skipIfWindows`
- `decorator @add_test_categories(["fork"])`
- `decorator @skipIfWindows`
- `decorator @add_test_categories(["fork"])`
- `decorator @skipIfWindows`
- `decorator @add_test_categories(["fork"])`
- `decorator @skipIfWindows`
- `decorator @add_test_categories(["fork"])`

## Integration Points
This report only uses listed sources. Within the listed subset, the closest integration files are `Makefile`, `main.cpp`. The module depends on the LLDB test harness to map `self.build()`, `createTestTarget()`, `expect*`, and `lldbutil` calls onto the local fixture executable.

## Risks
- Decorator conditions encode platform, compiler, runtime, or expected-failure assumptions; weakening them can turn known unsupported configurations into noisy failures.
- Process-control tests can be flaky when signals, forks, threads, or stop reasons differ across targets.

## Test and Build Signals
test methods: test_expr_with_fork, test_expr_with_vfork, test_expr_with_fork_trap, test_expr_with_fork_follow_child, test_expr_with_vfork_follow_child, test_expr_with_fork_stop_on_fork, test_expr_with_fork_stop_on_fork_process_state, test_expr_with_vfork_stop_on_fork, test_expr_with_vfork_stop_on_fork_process_state, test_expr_with_vfork_stop_on_fork_breakpoints_work, test_expr_with_fork_stop_on_fork_false, test_expr_with_vfork_stop_on_fork_false. LLDB command strings include `Test that expressions that call functions which fork can be evaluated successfully. Fork events during expression evaluation are handled by RunThreadPlan, which silently resumes them by default. The stop-on-fork option on EvaluateExpressionOptions can be used to interrupt the expression on fork.`, `import lldb from lldbsuite.test.decorators import * from lldbsuite.test.lldbtest import * from lldbsuite.test import lldbutil class ExprWithForkTestCase(TestBase): NO_DEBUG_INFO_TESTCASE = True # --- Basic expression evaluation across fork/vfork --- @skipIfWindows @add_test_categories([`, `]) def test_expr_with_fork(self):`, `Test that expression evaluation succeeds when the expression calls fork().`, `self.build() (target, process, thread, bkpt) = lldbutil.run_to_source_breakpoint( self,`, `) ) self.expect_expr(`. assertion signal comes from `self.expect`, `expect_expr`, and `assert*` checks embedded in the test body. marked as not requiring debug info.

## Source Notes
- Lines: 435; bytes: 16913.
