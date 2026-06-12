# Research: sources/llvm-project/libc/src/stdio/scanf_core/scanf_config.h

## Purpose

`scanf_config.h` is the compile-time configuration header for scanf-core. It is intentionally minimal and receives option definitions from the build system.

## Important APIs/data structures

The significant configuration macros are supplied externally, especially `LIBC_COPT_SCANF_DISABLE_FLOAT` and `LIBC_COPT_SCANF_DISABLE_INDEX_MODE` as set by the scanf CMake file.

## Control flow

There is no runtime control flow. The header participates through preprocessor conditionals in parser and converter files.

## Dependencies

It depends on build-system compile options rather than source-level includes.

## Integration points

It integrates with the scanf parser, converter dispatcher, and CMake configuration targets.

## Risks

Risks include build options not being propagated to all header-library users, producing inconsistent parser/converter behavior.

## Test/build signals

Build signals are successful scanf builds with each option enabled and disabled. Test signals are float conversions disappearing when disabled and positional mode behavior matching configuration.
