# Research: sources/llvm-project/lldb/test/API/types/TestRecursiveTypes.py

## Purpose
- Participates in the LLDB API type-display tests, checking debugger rendering or expression evaluation for C/C++ scalar and recursive types.
- Test entry points include test_recursive_type_1, test_recursive_type_2.

## Important APIs/Data Structures
- Classes: RecursiveTypesTestCase(TestBase).
- Functions/methods: setUp, test_recursive_type_1, test_recursive_type_2, print_struct.
- Key helper calls observed: setUp, line_number, build, setTearDownCleanup, print_struct, runCmd, run_break_set_by_file_and_line, getBuildArtifact.

## Control Flow
- The test builds local fixtures through `self.build()` before launching, attaching, or loading the resulting binary.
- LLDB command execution flows through `runCmd`/`expect`, then assertions compare command output, process status, or captured values.

## Dependencies
- Imports: lldb, lldbsuite.test.lldbutil, lldbsuite.test.lldbtest.
- Depends on the LLDB test runner conventions for build directories, platform selection, and assertion reporting.

## Integration Points
- Uses `lldbutil` helpers for breakpoints, target working-directory paths, process synchronization, or LLDB utility assertions.

## Risks
- Primary risk is harness drift: helper names, build variables, or expected LLDB output can change outside this file.

## Test and Build Signals
- Discovered by the LLDB API suite as 2 test method(s).
- Successful `self.build()` and subsequent process launch/attach are required build signals.
