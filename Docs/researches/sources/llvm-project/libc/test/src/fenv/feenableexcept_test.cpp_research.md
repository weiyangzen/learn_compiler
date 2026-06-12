# Research: sources/llvm-project/libc/test/src/fenv/feenableexcept_test.cpp

## Purpose
Tests enabling and disabling floating-point exception traps and reading the enabled mask.

## Important APIs/Data Structures
Uses feenableexcept, fedisableexcept, fegetexcept, architecture macros, fenv macros, and the standard exception constants.

## Control Flow
On Arm/RISC-V it first probes whether trap enabling is supported and returns early if not. It then disables all traps, enables one through five exception OR combinations, checks fegetexcept, and disables the same mask.

## Dependencies
Depends on fenv enable/disable/get functions, FEnvSafeTest, UnitTest, architecture property macros, and excepts.h.

## Integration Points
Registered by fenv/CMakeLists.txt as a normal fenv unit test because it checks masks without intentionally trapping.

## Risks
Hardware that does not support traps may skip on some architectures. Repeated combinations can leave state behind if disable fails, so FEnvSafeTest cleanup is important.

## Test/Build Signals
Runtime signal is fegetexcept matching each enabled mask and returning to zero after disable operations.
