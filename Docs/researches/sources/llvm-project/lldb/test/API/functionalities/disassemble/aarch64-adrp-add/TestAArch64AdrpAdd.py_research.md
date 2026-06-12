# Research: sources/llvm-project/lldb/test/API/functionalities/disassemble/aarch64-adrp-add/TestAArch64AdrpAdd.py

## Purpose
This Python file is an LLDB API test for `disassemble/aarch64-adrp-add`. It builds or loads the local fixture, drives LLDB commands/API calls, and asserts debugger-visible formatting or behavior at controlled stop points.
It has 71 lines and sits beside these listed files: `TestAArch64AdrpAdd.py, a.out-arm64.yaml, a.out-arm64_32.yaml, main.c`.

## Important APIs and Data Structures
- Imports: `from lldbsuite.test import lldbutil`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`
- Class `TestAArch64AdrpAdd` derives from `TestBase` and defines `test_arm64, test_arm64_32, disassemble_check_for_hi_and_foo`.
- Functions/methods observed: `test_arm64(self)`, `test_arm64_32(self)`, `disassemble_check_for_hi_and_foo(self, target, func, binaryname)`
- Decorators encode test gating or formatter registration details: `no_debug_info_test`, `skipIfLLVMTargetMissing('AArch64')`
- LLDB/test APIs used include `lldb.SBStream`

## Control Flow
- Test entry points are `test_arm64`, `test_arm64_32`.

## Dependencies
- Python imports establish dependencies on `from lldbsuite.test import lldbutil`, `from lldbsuite.test.decorators import *`, `from lldbsuite.test.lldbtest import *`.
- Runtime behavior depends on the LLDB Python API and LLDB test-suite helpers being available in the test environment.
- References listed sibling `a.out-arm64.yaml` directly or by module name.
- References listed sibling `a.out-arm64_32.yaml` directly or by module name.
- References listed sibling `main.c` directly or by module name.

## Integration Points
- Integrated through the LLDB API test runner, which discovers `TestBase` subclasses and their `test*` methods.

## Risks
- Assertions are sensitive to LLDB command output wording, formatter category state, and target language defaults.
- Decorator-based skips or expected failures must stay aligned with platform/compiler support or the test can silently stop covering a scenario.

## Test and Build Signals
- Discovered test methods: `test_arm64`, `test_arm64_32`.
- Harness decorators/signals: `no_debug_info_test`, `skipIfLLVMTargetMissing('AArch64')`.
