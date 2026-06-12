# Research: sources/llvm-project/lldb/test/API/commands/expression/import-std-module/non-module-type-separation/TestNonModuleTypeSeparation.py

## Purpose
Test that LLDB is separating C++ module types and debug information types in the scratch AST. It defines `TestCase` and exercises `test`.

## Important APIs/Data Structures
- `class TestCase(TestBase)`
- `method test()`
- `lldb.SBFileSpec`
- `lldbutil.run_to_source_breakpoint`

## Control Flow
The test flow builds the local fixture, then runs to a source breakpoint, then creates or validates breakpoints, then evaluates expressions and checks result types, values, or diagnostics.

## Dependencies
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `decorator @add_test_categories(["libc++"])`
- `decorator @skipIf(compiler=no_match("clang"))`
- `decorator @skipIf(macos_version=["<", "15.0"])`

## Integration Points
This report only uses listed sources. Within the listed subset, the closest integration files are `Makefile`, `main.cpp`. The module depends on the LLDB test harness to map `self.build()`, `createTestTarget()`, `expect*`, and `lldbutil` calls onto the local fixture executable.

## Risks
- Decorator conditions encode platform, compiler, runtime, or expected-failure assumptions; weakening them can turn known unsupported configurations into noisy failures.
- Std-module tests are sensitive to module cache state, sysroot/header layout, debug-info content, and libc++/libstdc++ differences.

## Test and Build Signals
test methods: test. LLDB command strings include `self.build() lldbutil.run_to_source_breakpoint( self,`, `# First muddy the scratch AST with non-C++ module types. self.expect_expr(`, `, result_type=vector_type, result_children=children) self.expect_expr(`, `settings set target.import-std-module true`, `, result_type=module_vector_type, result_children=children) # Test mixed debug info/module types self.expect_expr(`, `settings set target.import-std-module false`. assertion signal comes from `self.expect`, `expect_expr`, and `assert*` checks embedded in the test body.

## Source Notes
- Lines: 107; bytes: 3698.
