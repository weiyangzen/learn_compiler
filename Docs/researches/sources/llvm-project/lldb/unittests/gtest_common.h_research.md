# Research: sources/llvm-project/lldb/unittests/gtest_common.h

## Purpose
Defines LLDB's force-included gtest common header guard and prevents manual inclusion.

## Important APIs/Data Structures
LLDB_UNITTESTS_GTEST_COMMON_H include guard, LLDB_GTEST_COMMON_H sentinel, preprocessor #error.

## Control Flow
If LLDB_GTEST_COMMON_H is already defined, the header emits an error saying it should not be included manually; otherwise it defines the sentinel.

## Dependencies
No library dependencies; it is pure preprocessor structure.

## Integration Points
Acts as a global unittest compilation header for LLDB, giving the test build a controlled place for common definitions while discouraging content growth.

## Risks
The file warns that adding contents is risky because it affects every LLDB unittest translation unit.

## Test/Build Signals
Compile-time signal only: improper inclusion ordering trips the #error.
