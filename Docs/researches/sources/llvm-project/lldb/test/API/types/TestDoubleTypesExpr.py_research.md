# Research: sources/llvm-project/lldb/test/API/types/TestDoubleTypesExpr.py

## Purpose
- Participates in the LLDB API type-display tests, checking debugger rendering or expression evaluation for C/C++ scalar and recursive types.
- Test entry points include test_double_type, test_double_type_from_block.

## Important APIs/Data Structures
- Classes: DoubleTypesExprTestCase(GenericTester).
- Functions/methods: test_double_type, test_double_type_from_block.
- Key helper calls observed: build_and_run_expr, set.

## Control Flow
- The test builds local fixtures through `self.build()` before launching, attaching, or loading the resulting binary.

## Dependencies
- Imports: AbstractBase, lldb, lldbsuite.test.decorators, lldbsuite.test.lldbtest, lldbsuite.test.
- Decorators/conditions: skipUnlessDarwin.
- Depends on the LLDB test runner conventions for build directories, platform selection, and assertion reporting.

## Integration Points
- Uses `lldbutil` helpers for breakpoints, target working-directory paths, process synchronization, or LLDB utility assertions.
- Integrates with `AbstractBase.GenericTester` so individual type tests delegate common build/run/oracle comparison logic.

## Risks
- Primary risk is harness drift: helper names, build variables, or expected LLDB output can change outside this file.

## Test and Build Signals
- Discovered by the LLDB API suite as 2 test method(s).
- Successful `self.build()` and subsequent process launch/attach are required build signals.
