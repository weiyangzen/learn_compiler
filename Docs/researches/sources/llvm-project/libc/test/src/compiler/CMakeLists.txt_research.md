# Research: sources/llvm-project/libc/test/src/compiler/CMakeLists.txt

## Purpose
Registers the stack check guard/failure unit test.

## Important APIs/Data Structures
Uses `add_custom_target(libc_stack_chk_guard_unittests)` and `add_libc_unittest(stack_chk_guard_test)` with `COMPILE_OPTIONS -fstack-protector-all`.

## Control Flow
CMake declares one test source and forces stack protector instrumentation for the target.

## Dependencies
Depends on signal macros, sanitizer macros, `__stack_chk_fail`, and `memset`.

## Integration Points
Connects compiler-runtime stack-smashing support to libc tests.

## Risks
Compiler and sanitizer interactions can affect stack protector behavior. The explicit compile option is essential for exercising this area.

## Test/Build Signals
CMake should compile `stack_chk_guard_test.cpp` with stack protector enabled and link the libc stack check failure implementation.
