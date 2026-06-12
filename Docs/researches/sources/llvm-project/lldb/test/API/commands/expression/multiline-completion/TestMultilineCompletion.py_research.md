# Research: sources/llvm-project/lldb/test/API/commands/expression/multiline-completion/TestMultilineCompletion.py

## Purpose
Test completion for multiline expressions. It defines `MultilineCompletionTest` and exercises `test_basic_completion`.

## Important APIs/Data Structures
- `class MultilineCompletionTest(PExpectTest)`
- `method start_expression_editor()`
- `method exit_expression_editor()`
- `method test_basic_completion()`
- `PExpectTest interactive driver`

## Control Flow
The test flow builds the local fixture, then creates or validates breakpoints, then evaluates expressions and checks result types, values, or diagnostics, then drives an interactive LLDB session through pexpect, then continues execution after stops to verify process state.

## Dependencies
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test.lldbpexpect import PExpectTest`
- `decorator @skipIfAsan`
- `decorator @skipIfEditlineSupportMissing`
- `decorator @expectedFailureAll(oslist=["freebsd"], bugnumber="llvm.org/pr49408")`
- `decorator @skipIf(oslist=["linux"], archs=["arm$", "aarch64"])`

## Integration Points
This report only uses listed sources. Within the listed subset, the closest integration files are `Makefile`, `main.c`. The module depends on the LLDB test harness to map `self.build()`, `createTestTarget()`, `expect*`, and `lldbutil` calls onto the local fixture executable.

## Risks
- Decorator conditions encode platform, compiler, runtime, or expected-failure assumptions; weakening them can turn known unsupported configurations into noisy failures.
- Completion tests are sensitive to prompt state, exact prefix lengths, imported declarations, and Clang completion behavior.
- Process-control tests can be flaky when signals, forks, threads, or stop reasons differ across targets.

## Test and Build Signals
test methods: test_basic_completion. LLDB command strings include `Test completion for multiline expressions.`, `import lldb from lldbsuite.test.decorators import * from lldbsuite.test.lldbtest import * from lldbsuite.test.lldbpexpect import PExpectTest class MultilineCompletionTest(PExpectTest): def start_expression_editor(self):`, `Starts the multiline expression editor.`, `expression\n`, `) def exit_expression_editor(self):`, `Exits the multiline expression editor.`. assertion signal comes from `self.expect`, `expect_expr`, and `assert*` checks embedded in the test body.

## Source Notes
- Lines: 68; bytes: 2617.
