# Research: sources/llvm-project/lldb/test/API/commands/expression/import-std-module/conflicts/TestStdModuleWithConflicts.py

## Purpose
Test importing the 'std' C++ module and check if we can handle prioritizing the conflicting functions from debug info and std module. See also import-std-module/basic/TestImportStdModule.py for the same test on a 'clean' code base without conflicts. It defines `TestImportStdModuleConflicts` and exercises `test`.

## Important APIs/Data Structures
- `class TestImportStdModuleConflicts(TestBase)`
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
test methods: test. LLDB command strings include `]) def test(self): self.build() lldbutil.run_to_source_breakpoint( self,`, `settings set target.import-std-module true`, `) self.expect_expr(`, `expr char char_a = 'b'; char char_b = 'a'; std::swap(char_a, char_b); char_a`, `code base without conflicts. """ from lldbsuite.test.decorators import * from lldbsuite.test.lldbtest import * from lldbsuite.test import lldbutil class TestImportStdModuleConflicts(TestBase): @add_test_categories(["libc++"]) @skipIf(compiler=no_match("clang")) @skipIf(macos_version=["<", "15.0"]) def test(self): self.build() lldbutil.run_to_source_breakpoint( self, "// Set break point at this line.", lldb.SBFileSpec("main.cpp") ) self.runCmd("settings set target.import-std-module true") self.expect_expr("std::abs(-42)", result_type="int", result_value="42") self.expect_expr("std::div(2, 1).quot", result_type="int", result_value="2") self.expect_expr( "(std::size_t)33U", result_type="std::size_t", result_value="33" ) self.expect( "expr char char_a =`. assertion signal comes from `self.expect`, `expect_expr`, and `assert*` checks embedded in the test body.

## Source Notes
- Lines: 36; bytes: 1226.
