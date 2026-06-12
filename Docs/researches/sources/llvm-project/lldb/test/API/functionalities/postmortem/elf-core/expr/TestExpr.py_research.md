# Research: sources/llvm-project/lldb/test/API/functionalities/postmortem/elf-core/expr/TestExpr.py

## Purpose
This postmortem expression test loads an ELF core and verifies that LLDB can evaluate expressions from core-file state without a live process. The file has 56 source lines and belongs to the focused `group_006165` LLDB functionality/postmortem subset.

## Important APIs/data structures
Important classes: CoreExprTestCase. Functions/methods: setUp, test_result_var, test_persist_var, test_context_object. Test entry points: test_result_var, test_persist_var, test_context_object. Imports include lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test, showing the harness and API surface used by this file. Decorators/signals include skipIfLLVMTargetMissing("X86"). LLDB API calls observed include CreateTarget, LoadCore, EvaluateExpression.

## Control Flow
Control starts in the LLDB test runner, instantiates the `TestBase` subclass or plugin object, prepares targets/processes or synthetic thread data, and then performs assertions through SB API calls and command interpreter output.

## Dependencies
This file depends on LLDB Python API / command interpreter, LLDB test harness (`lldbsuite.test`), core/minidump loading support. It is intentionally coupled to the path-local LLDB API test layout and generated build artifacts.

## Integration Points
Integration point: the LLDB API test runner discovers the Python test, Makefile, script, or YAML fixture by directory convention and uses build artifacts from the same test directory.

## Risks
The tests are sensitive to LLDB command output, SB API validity checks, platform decorators, and exact thread/register IDs.

## test/build signals
Runnable test methods: `test_result_var`, `test_persist_var`, `test_context_object`. Uses SB API assertions for structural validation.
