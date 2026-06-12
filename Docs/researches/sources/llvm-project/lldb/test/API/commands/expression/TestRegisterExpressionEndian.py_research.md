# Research: sources/llvm-project/lldb/test/API/commands/expression/TestRegisterExpressionEndian.py

## Purpose
Check that registers written to memory for expression evaluation are written using the target's endian not the host's.

## Important APIs/Data Structures
- Classes: `Endian, `Responder, `TestXMLRegisterFlags`.
- Decorators/markers include: `skipIfXmlSupportMissing, `skipIfRemote, `skipIfLLVMTargetMissing("AArch64"), `skipIfXmlSupportMissing, `skipIfRemote, `skipIfLLVMTargetMissing("SystemZ")`.

## Control Flow
Dotest imports the module, applies decorators/skip conditions, builds any adjacent inferior when requested, then drives LLDB through `self.expect`, `lldbutil`, SB API calls, command scripts, or subprocess invocations.

## Dependencies
- Imports: from enum import Enum, from textwrap import dedent, import lldb, from lldbsuite.test.lldbtest import *, from lldbsuite.test.decorators import *, from lldbsuite.test.gdbclientutils import *, from lldbsuite.test.lldbgdbclient import GDBRemoteTestBase.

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
