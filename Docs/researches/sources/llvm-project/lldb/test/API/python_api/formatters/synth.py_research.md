# Research: sources/llvm-project/lldb/test/API/python_api/formatters/synth.py

## Purpose

This Python file defines an LLDB API test for `formatters`.

## Important APIs and Data Structures

Important test structures include classes `jasSynthProvider`, `CCCSynthProvider`, `Empty1SynthProvider`, `Empty2SynthProvider`; functions `ccc_summary`, `ccc_synthetic`, `bar_int_synthetic`, `empty1_summary`, `empty2_summary`, `__lldb_init_module`, `__init__`, `num_children`, `get_child_at_index`, `get_child_index`, `__init__`, `num_children`, and 8 more; and SB/API calls `FindFirstType`, `GetChildMemberWithName`, `GetNonSyntheticValue`, `GetSyntheticValue`, `SBData`, `SBTypeNameSpecifier`, `SBTypeSummary`, `SBTypeSynthetic`, `SBValue`.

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
