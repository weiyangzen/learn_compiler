# Research: sources/llvm-project/libc/src/__support/CPP/type_traits.h

## Purpose
Aggregates libc-local type trait headers into a single include.

## Important APIs/Data Structures
Includes add-reference/pointer traits, storage, boolean constants, conditional/decay/enable_if, invocation traits, arithmetic/category traits, constructibility/copy/move traits, cv/ref removal, signedness conversion, and true/false/type identity/void helpers.

## Control Flow
No local runtime flow; this header provides a dependency aggregation layer so including code can access all listed traits.

## Dependencies
Depends on individual `type_traits/*.h` headers and macro/property headers through the CMake target.

## Integration Points
Central include for most `CPP` support headers and libc templates that need standard-trait equivalents.

## Risks
Aggregate/header-list drift can cause code to compile only with direct includes or fail in modular builds. Some traits use compiler builtins with fallback behavior that may differ by compiler.

## Test/Build Signals
CMake target `type_traits`; build signal is successful compilation of all consumers and trait-specific static assertion tests.
