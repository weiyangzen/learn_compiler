# Research: sources/llvm-project/libc/test/src/__support/CPP/limits_test.cpp

## Purpose
Unit tests for libc's `cpp::numeric_limits` subset.

## Important APIs/data structures
Uses `cpp::numeric_limits`, `big_int`, config macros, type-property macros, and optional uint128 limits.

## Control flow
Tests assert that core type limits follow expected signed/unsigned and min/max properties, including 128-bit coverage when available.

## Dependencies
Depends on `CPP/limits`, `big_int`, and type availability macros.

## Integration points
Guards numeric constants used by internal conversion and math code.

## Risks
Target-specific integer type availability affects coverage.

## Test/build signals
Passing assertions indicate local limits match expected type properties.
