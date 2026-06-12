# Research: sources/llvm-project/lldb/unittests/SBTestingSupport/SBTestUtilities.cpp

## Purpose
This file implements SB API test helpers for querying target support and loading core files from YAML fixtures.

## Important APIs/Data Structures
`DebuggerSupportsLLVMTarget` reads `SBDebugger::GetBuildConfiguration()` structured data. `LoadCore` uses `TestFile::fromYamlFile`, temporary files, `SBDebugger::CreateTarget`, `SBTarget::LoadCore`, `SBError`, and returns an `std::pair<SBTarget, SBProcess>`.

## Control Flow
The target-support helper walks the build configuration's `targets.value` array and compares strings. `LoadCore` materializes binary and core YAML files to temporary files, creates a target without dependent modules, selects it, loads the core, discards both temporary files, and returns the live SB objects.

## Dependencies
Dependencies include `SBTestUtilities.h`, LLDB testing file utilities, `SBStructuredData`, `SBTarget`, LLVM expected-error matchers, and GoogleTest.

## Integration Points
These helpers are used by SB-oriented tests that need to skip unsupported targets or build transient target/core fixtures through the public API.

## Risks
The helpers use GoogleTest expectations inside utility functions, so callers receive partially constructed SB objects if an earlier expectation fails. Temporary file lifetime is safe only because LLDB has already opened or loaded the files before discard.

## Test/Build Signals
Passing consuming tests signal that YAML fixture materialization and SB core loading work in the current build configuration.
