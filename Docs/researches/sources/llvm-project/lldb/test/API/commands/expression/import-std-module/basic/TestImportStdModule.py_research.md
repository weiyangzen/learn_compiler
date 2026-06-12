# Research: sources/llvm-project/lldb/test/API/commands/expression/import-std-module/basic/TestImportStdModule.py

## Purpose
Test importing the 'std' C++ module and evaluate expressions with it. It defines `ImportStdModule` and exercises `test`, `test_non_cpp_language`.

## Important APIs/Data Structures
- `class ImportStdModule(TestBase)`
- `method test()`
- `method test_non_cpp_language()`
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
- `decorator @add_test_categories(["libc++"])`
- `decorator @skipIf(compiler=no_match("clang"))`
- `decorator @skipIf(macos_version=["<", "15.0"])`

## Integration Points
This report only uses listed sources. Within the listed subset, the closest integration files are `Makefile`, `main.cpp`. The module depends on the LLDB test harness to map `self.build()`, `createTestTarget()`, `expect*`, and `lldbutil` calls onto the local fixture executable.

## Risks
- Decorator conditions encode platform, compiler, runtime, or expected-failure assumptions; weakening them can turn known unsupported configurations into noisy failures.
- Std-module tests are sensitive to module cache state, sysroot/header layout, debug-info content, and libc++/libstdc++ differences.
- Objective-C tests require runtime/framework support and may be platform constrained.

## Test and Build Signals
test methods: test, test_non_cpp_language. LLDB command strings include `Test importing the 'std' C++ module and evaluate expressions with it.`, `]) def test(self): self.build() lldbutil.run_to_source_breakpoint( self,`, `settings set target.import-std-module true`, `) self.expect_expr(`, `) # Using types from std. self.expect_expr(`, `) # Calling templated functions that return non-template types. self.expect_expr(`. assertion signal comes from `self.expect`, `expect_expr`, and `assert*` checks embedded in the test body.

## Source Notes
- Lines: 58; bytes: 2255.
