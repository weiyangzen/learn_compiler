# Research: sources/llvm-project/lldb/test/API/commands/expression/argument_passing_restrictions/TestArgumentPassingRestrictions.py

## Purpose
This is a test to ensure that both lldb is reconstructing the right calling convention for a CXXRecordDecl as represented by: DW_CC_pass_by_reference DW_CC_pass_by_value and to also make sure that the ASTImporter is copy

## Important APIs/Data Structures
- Classes: `TestArgumentPassingRestrictions`.
- Decorators/markers include: `skipIfWasm, `skipIf(compiler="clang", compiler_version=["<", "7.0"])`.

## Control Flow
Dotest imports the module, applies decorators/skip conditions, builds any adjacent inferior when requested, then drives LLDB through `self.expect`, `lldbutil`, SB API calls, command scripts, or subprocess invocations.

## Dependencies
- Imports: import lldb, from lldbsuite.test.decorators import *, from lldbsuite.test.lldbtest import *, from lldbsuite.test import lldbutil.

## Integration Points
- Discovered by the LLDB API test harness when named `Test*.py`, or imported/registered by adjacent command-script tests when it is a support module.
- Often pairs with adjacent Makefile and C/C++/ObjC sources that provide the inferior being debugged.

## Risks
- Skip decorators and platform assumptions determine whether coverage actually runs.
- String-based command expectations are sensitive to diagnostic wording.
- Tests that launch subprocesses, threads, or command scripts can be timing/environment sensitive.

## Test and Build Signals
- Run this file with `dotest.py` or through `check-lldb-api` using the path as a filter.
- Passing signal is successful build/import plus all `self.expect`/SB API assertions.
