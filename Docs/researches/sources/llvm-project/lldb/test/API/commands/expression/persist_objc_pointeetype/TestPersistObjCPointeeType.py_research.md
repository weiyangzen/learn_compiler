# Research: sources/llvm-project/lldb/test/API/commands/expression/persist_objc_pointeetype/TestPersistObjCPointeeType.py

## Purpose
Test that we can p *objcObject It defines `PersistObjCPointeeType` and exercises `test_with`.

## Important APIs/Data Structures
- `class PersistObjCPointeeType(TestBase)`
- `method setUp()`
- `method test_with()`
- `lldbutil.run_break_set_by_file_and_line`

## Control Flow
The test flow builds the local fixture, then evaluates expressions and checks result types, values, or diagnostics.

## Dependencies
- `import lldb`
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `decorator @skipIf(archs=["i386", "i686"])`
- `decorator @skipIf`
- `decorator @add_test_categories(["objc"])`

## Integration Points
This report only uses listed sources. Within the listed subset, the closest integration files are `Makefile`. The module depends on the LLDB test harness to map `self.build()`, `createTestTarget()`, `expect*`, and `lldbutil` calls onto the local fixture executable.

## Risks
- Decorator conditions encode platform, compiler, runtime, or expected-failure assumptions; weakening them can turn known unsupported configurations into noisy failures.
- Objective-C tests require runtime/framework support and may be platform constrained.

## Test and Build Signals
test methods: test_with. LLDB command strings include `expression *self`. assertion signal comes from `self.expect`, `expect_expr`, and `assert*` checks embedded in the test body.

## Source Notes
- Lines: 55; bytes: 1484.
