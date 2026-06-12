# Research: sources/llvm-project/lldb/test/API/types/TestLongTypesExpr.py

## Purpose
- Participates in the LLDB API type-display tests, checking debugger rendering or expression evaluation for C/C++ scalar and recursive types.
- Test entry points include test_long_type, test_long_type_from_block, test_unsigned_long_type, test_unsigned_long_type_from_block, test_long_long_type, test_long_long_type_from_block.

## Important APIs/Data Structures
- Classes: LongTypesExprTestCase(GenericTester).
- Functions/methods: test_long_type, test_long_type_from_block, test_unsigned_long_type, test_unsigned_long_type_from_block, test_long_long_type, test_long_long_type_from_block, test_unsigned_long_long_type, test_unsigned_long_long_type_from_block.
- Key helper calls observed: build_and_run_expr.

## Control Flow
- The test builds local fixtures through `self.build()` before launching, attaching, or loading the resulting binary.

## Dependencies
- Imports: AbstractBase, lldbsuite.test.decorators.
- Decorators/conditions: skipUnlessDarwin.
- Depends on the LLDB test runner conventions for build directories, platform selection, and assertion reporting.

## Integration Points
- Integrates with `AbstractBase.GenericTester` so individual type tests delegate common build/run/oracle comparison logic.

## Risks
- Primary risk is harness drift: helper names, build variables, or expected LLDB output can change outside this file.

## Test and Build Signals
- Discovered by the LLDB API suite as 8 test method(s).
- Successful `self.build()` and subsequent process launch/attach are required build signals.
