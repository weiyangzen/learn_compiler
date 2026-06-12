# Research: sources/llvm-project/lldb/test/API/commands/expression/persistent_types/TestPersistentTypes.py

## Purpose
Test that lldb persistent types works correctly. It defines `PersistenttypesTestCase` and exercises `test_persistent_types`.

## Important APIs/Data Structures
- `class PersistenttypesTestCase(TestBase)`
- `method test_persistent_types()`

## Control Flow
The test flow builds the local fixture, then creates or validates breakpoints, then evaluates expressions and checks result types, values, or diagnostics.

## Dependencies
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `decorator @skipIfWasm`

## Integration Points
This report only uses listed sources. Within the listed subset, the closest integration files are `Makefile`, `TestNestedPersistentTypes.py`, `main.c`. The module depends on the LLDB test harness to map `self.build()`, `createTestTarget()`, `expect*`, and `lldbutil` calls onto the local fixture executable.

## Risks
- Decorator conditions encode platform, compiler, runtime, or expected-failure assumptions; weakening them can turn known unsupported configurations into noisy failures.

## Test and Build Signals
test methods: test_persistent_types. LLDB command strings include `import lldb from lldbsuite.test.decorators import * from lldbsuite.test.lldbtest import * from lldbsuite.test import lldbutil @skipIfWasm # no expression evaluation class PersistenttypesTestCase(TestBase): def test_persistent_types(self):`, `breakpoint set --name main`, `expression struct $foo { int a; int b; };`, `expression struct $foo $my_foo; $my_foo.a = 2; $my_foo.b = 3;`, `expression $my_foo`, `expression typedef int $bar`. assertion signal comes from `self.expect`, `expect_expr`, and `assert*` checks embedded in the test body.

## Source Notes
- Lines: 71; bytes: 2367.
