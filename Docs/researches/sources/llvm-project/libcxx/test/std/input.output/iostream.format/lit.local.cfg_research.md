# Research: sources/llvm-project/libcxx/test/std/input.output/iostream.format/lit.local.cfg

## Purpose

This lit configuration file customizes test execution for the `iostream.format` standard-test directory.

## Important APIs and Data Structures

The important data structure is the lit `config` object supplied by the test runner. This file can mutate feature requirements, substitutions, or environment details for tests beneath this directory.

## Control Flow

When lit discovers tests in this subtree, it loads `lit.local.cfg` before running them. Any statements in the file affect descendant tests such as input-stream and output-stream conformance checks.

## Dependencies

It depends on LLVM lit rather than C++ headers. Its available APIs are the Python configuration objects provided by libc++ test infrastructure.

## Integration Points

The file is an integration point between the source-level tests and the build/test runner, allowing directory-specific policy without editing every `.pass.cpp` file.

## Risks

Risks include applying an overly broad feature change that silently skips or misconfigures many iostream tests. Because it is directory-scoped, small edits can have wide test-suite impact.

## Test/Build Signals

The signal is lit successfully loading this config and then discovering/running the descendant tests with the intended feature set. Syntax errors would fail test discovery before compilation.
