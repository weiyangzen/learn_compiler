# Research: sources/llvm-project/lldb/test/API/commands/expression/inline-namespace/TestInlineNamespace.py

## Purpose
Test that we correctly handle inline namespaces. It defines `TestInlineNamespace` and exercises `test`.

## Important APIs/Data Structures
- `class TestInlineNamespace(TestBase)`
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
This report only uses listed sources. Within the listed subset, the closest integration files are `Makefile`, `main.cpp`. The module depends on the LLDB test harness to map `self.build()`, `createTestTarget()`, `expect*`, and `lldbutil` calls onto the local fixture executable.

## Risks
- Decorator conditions encode platform, compiler, runtime, or expected-failure assumptions; weakening them can turn known unsupported configurations into noisy failures.

## Test and Build Signals
test methods: test. LLDB command strings include `import lldb from lldbsuite.test.decorators import * from lldbsuite.test.lldbtest import * from lldbsuite.test import lldbutil @skipIfWasm # no expression evaluation class TestInlineNamespace(TestBase): def test(self): self.build() lldbutil.run_to_source_breakpoint( self,`, `) ) # The 'A::B::f' function must be found via 'A::f' as 'B' is an inline # namespace. self.expect_expr(`, `) # But we should still find the function when we pretend the inline # namespace is not inline. self.expect_expr(`, `) self.expect_expr(`, `) # FIXME: should be ambiguous lookup but ClangExpressionDeclMap takes # first global variable that the lookup found, which in this case # is A::B::global_var self.expect_expr(`, `expr A::E::global_var`. assertion signal comes from `self.expect`, `expect_expr`, and `assert*` checks embedded in the test body.

## Source Notes
- Lines: 81; bytes: 3113.
