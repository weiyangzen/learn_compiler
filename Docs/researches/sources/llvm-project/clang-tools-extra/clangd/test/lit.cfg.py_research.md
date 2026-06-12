# Research: sources/llvm-project/clang-tools-extra/clangd/test/lit.cfg.py

## Purpose

Defines the main lit configuration for clangd's test suite.

## Important APIs and Data Structures

`config`, `lit.formats`, substitutions, suffixes, environment setup, and feature flags are the key data structures.

## Control Flow

When lit starts, this script names the suite, configures test format and source/exec roots, wires substitutions for clangd tools, and sets environment variables/features needed by tests.

## Dependencies

Depends on LLVM lit Python APIs, generated site configuration, and build-tree tool paths.

## Integration Points

Integrated by CMake-generated lit site configs and `check-clangd` test execution.

## Risks

Incorrect substitutions or environment setup cause many tests to fail with tool-not-found or wrong-path errors.

## Test and Build Signals

Signals are lit discovery listing clangd tests and running them with expected substitutions/features.
