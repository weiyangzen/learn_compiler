# Research: sources/llvm-project/lldb/test/API/commands/expression/persistent_result/TestPersistentResult.py

## Purpose
Test controlling `expression` result variables are persistent. It defines `TestCase` and exercises `test_enable_persistent_result`, `test_disable_persistent_result`, `test_expression_persists_result`, `test_p_does_not_persist_results`.

## Important APIs/Data Structures
- `class TestCase(TestBase)`
- `method setUp()`
- `method test_enable_persistent_result()`
- `method test_disable_persistent_result()`
- `method test_expression_persists_result()`
- `method test_p_does_not_persist_results()`
- `lldb.SBFileSpec`
- `lldbutil.run_to_source_breakpoint`

## Control Flow
The test flow builds the local fixture, then runs to a source breakpoint, then creates or validates breakpoints, then evaluates expressions and checks result types, values, or diagnostics.

## Dependencies
- `import lldb`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test import lldbutil`

## Integration Points
This report only uses listed sources. Within the listed subset, the closest integration files are `Makefile`, `main.c`. The module depends on the LLDB test harness to map `self.build()`, `createTestTarget()`, `expect*`, and `lldbutil` calls onto the local fixture executable.

## Risks
- The main risk is false confidence from matching only one compiler/debug-info/runtime shape when expression evaluation behavior varies by target.

## Test and Build Signals
test methods: test_enable_persistent_result, test_disable_persistent_result, test_expression_persists_result, test_p_does_not_persist_results. LLDB command strings include `Test controlling \`expression\` result variables are persistent.`, `import lldb from lldbsuite.test.lldbtest import * from lldbsuite.test.decorators import * from lldbsuite.test import lldbutil class TestCase(TestBase): def setUp(self): TestBase.setUp(self) self.build() lldbutil.run_to_source_breakpoint(self,`, `expression --persistent-result on -- i`, `]) # Verify the lifetime of $0 extends beyond the \`expression\` it was created in. self.expect(`, `expression --persistent-result off -- i`, `expression $0`. assertion signal comes from `self.expect`, `expect_expr`, and `assert*` checks embedded in the test body.

## Source Notes
- Lines: 38; bytes: 1508.
