# Research: sources/llvm-project/lldb/test/API/api/check_public_api_headers/TestPublicAPIHeaders.py

## Purpose
Test the integrity of the lldb public api directory containing SB*.h headers. There should be nothing unwanted there and a simpe main.cpp which includes SB*.h should compile and link with the LLDB framework.

## Important APIs/Data Structures
- Classes: `SBDirCheckerCase`.
- Decorators/markers include: `skipIfNoSBHeaders, `skipIfRemote, `skipUnlessDarwin, `skipUnlessTargetIsHost`.

## Control Flow
Dotest imports the module, applies decorators/skip conditions, builds any adjacent inferior when requested, then drives LLDB through `self.expect`, `lldbutil`, SB API calls, command scripts, or subprocess invocations.

## Dependencies
- Imports: from lldbsuite.test.decorators import *, from lldbsuite.test.lldbtest import *, from lldbsuite.test import lldbutil.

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
