# Research: sources/llvm-project/lldb/test/API/commands/expression/context-object/TestContextObject.py

## Purpose
Tests expression evaluation in context of an object. It defines `ContextObjectTestCase` and exercises `test_context_object`.

## Important APIs/Data Structures
- `class ContextObjectTestCase(TestBase)`
- `method test_context_object()`
- `method setUp()`
- `lldb.SBFileSpec`
- `lldbutil.run_to_source_breakpoint`

## Control Flow
The test flow builds the local fixture, then runs to a source breakpoint, then creates or validates breakpoints, then evaluates expressions and checks result types, values, or diagnostics.

## Dependencies
- `import lldb`
- `import lldbsuite.test.lldbutil as lldbutil`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `decorator @skipIfWasm`

## Integration Points
This report only uses listed sources. Within the listed subset, the closest integration files are `Makefile`, `main.cpp`. The module depends on the LLDB test harness to map `self.build()`, `createTestTarget()`, `expect*`, and `lldbutil` calls onto the local fixture executable.

## Risks
- Decorator conditions encode platform, compiler, runtime, or expected-failure assumptions; weakening them can turn known unsupported configurations into noisy failures.
- Process-control tests can be flaky when signals, forks, threads, or stop reasons differ across targets.

## Test and Build Signals
test methods: test_context_object. LLDB command strings include `Tests expression evaluation in context of an object.`, `import lldb import lldbsuite.test.lldbutil as lldbutil from lldbsuite.test.decorators import * from lldbsuite.test.lldbtest import * @skipIfWasm # no expression evaluation class ContextObjectTestCase(TestBase): def test_context_object(self):`, `self.build() (target, process, thread, bkpt) = lldbutil.run_to_source_breakpoint( self,`, `, self.main_source_spec ) frame = thread.GetFrameAtIndex(0) # # Test C++ struct variable and reference-to-struct variable # for obj in`, `: obj_val = frame.FindVariable(obj) self.assertTrue(obj_val.IsValid()) # Test an empty expression evaluation value = obj_val.EvaluateExpression(`, `) self.assertTrue(obj_val.IsValid()) # Test an expression evaluation value = obj_val.EvaluateExpression(`. assertion signal comes from `self.expect`, `expect_expr`, and `assert*` checks embedded in the test body.

## Source Notes
- Lines: 148; bytes: 4930.
