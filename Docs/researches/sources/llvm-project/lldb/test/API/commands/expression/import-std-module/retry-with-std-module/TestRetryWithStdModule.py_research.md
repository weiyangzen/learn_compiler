# Research: sources/llvm-project/lldb/test/API/commands/expression/import-std-module/retry-with-std-module/TestRetryWithStdModule.py

## Purpose
Test printing the vector before enabling any C++ module setting. Set loading the import-std-module to 'fallback' which loads the module and retries when an expression fails to parse. It defines `TestCase` and exercises `test`.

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
test methods: test. LLDB command strings include `]) def test(self): self.build() lldbutil.run_to_source_breakpoint( self,`, `# Test printing the vector before enabling any C++ module setting. self.expect_expr(`, `, result_type=vec_type) # Set loading the import-std-module to 'fallback' which loads the module # and retries when an expression fails to parse. self.runCmd(`, `) # Printing the vector still works. This should return the same type # as before as this shouldn't use a C++ module type. self.expect_expr(`, `, result_type=vec_type) # This expression can only parse with a C++ module. LLDB should # automatically fall back to import the C++ module to get this working. self.expect_expr(`, `) # The 'a' and 'local' part can be parsed without loading a C++ module and will # load type/runtime information. The 'std::max...' part will fail to # parse without a C++ module. Make sure we reset all the relevant parts of # the C++ parser so that we don't end up with for example a second # definition of 'local' when retrying. self.expect_expr(`. assertion signal comes from `self.expect`, `expect_expr`, and `assert*` checks embedded in the test body.

## Source Notes
- Lines: 79; bytes: 3258.
