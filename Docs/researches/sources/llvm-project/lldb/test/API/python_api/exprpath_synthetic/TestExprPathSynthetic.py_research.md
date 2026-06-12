# Research: sources/llvm-project/lldb/test/API/python_api/exprpath_synthetic/TestExprPathSynthetic.py

## Purpose

This inline-test driver asks `lldbinline.MakeInlineTest` to turn annotated commands in `main.mm` into a Darwin-only LLDB API test for synthetic-child expression paths.

## Important APIs and Data Structures

Important test structures include classes None declared directly; functions None declared directly; and SB/API calls None declared directly.

## Control Flow

The LLDB test harness instantiates the `TestBase` subclass, optionally builds local fixtures, creates targets or debugger objects, drives breakpoints or commands, and asserts SB API results.

## Dependencies

It depends on the LLDB Python module, `lldbsuite.test` harness utilities/decorators, and any adjacent source/YAML/JSON/Makefile fixtures named by the test.

## Integration Points

This file is discovered by the LLDB API test runner. It integrates with neighboring fixture files through `self.build()`, `getBuildArtifact()`, `SBFileSpec`, source line markers, yaml2obj outputs, or inline-test comments.

## Risks

The main risks are API contract drift, platform-specific skips getting out of sync, fragile source-marker strings, and tests accidentally depending on stale process/debugger state.

## Test and Build Signals

Passing signals are successful LLDB API test execution, valid targets or command results, expected breakpoints/events/values, and no unexpected Python exceptions.
