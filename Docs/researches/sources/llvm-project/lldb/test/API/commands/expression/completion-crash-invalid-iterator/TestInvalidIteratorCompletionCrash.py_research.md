# Research: sources/llvm-project/lldb/test/API/commands/expression/completion-crash-invalid-iterator/TestInvalidIteratorCompletionCrash.py

## Purpose
LLDB API test module for the `completion-crash-invalid-iterator` expression scenario. It defines `TestCase` and exercises `test`.

## Important APIs/Data Structures
- `class TestCase(TestBase)`
- `method test()`
- `lldb.SBStringList`

## Control Flow
The test flow builds the local fixture, then creates or validates breakpoints, then asks the command interpreter for expression completions.

## Dependencies
- `from lldbsuite.test.decorators import *`
- `from lldbsuite.test.lldbtest import *`
- `from lldbsuite.test import lldbutil`
- `decorator @skipIf`

## Integration Points
This report only uses listed sources. Within the listed subset, the closest integration files are `Makefile`, `main.cpp`. The module depends on the LLDB test harness to map `self.build()`, `createTestTarget()`, `expect*`, and `lldbutil` calls onto the local fixture executable.

## Risks
- Decorator conditions encode platform, compiler, runtime, or expected-failure assumptions; weakening them can turn known unsupported configurations into noisy failures.
- Completion tests are sensitive to prompt state, exact prefix lengths, imported declarations, and Clang completion behavior.

## Test and Build Signals
test methods: test. assertion signal comes from `self.expect`, `expect_expr`, and `assert*` checks embedded in the test body.

## Source Notes
- Lines: 21; bytes: 661.
