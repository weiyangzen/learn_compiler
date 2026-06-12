# Research: sources/llvm-project/cross-project-tests/CMakeLists.txt

## Purpose
Configures LLVM cross-project tests that exercise interactions among enabled LLVM subprojects and tools.

## Important APIs/Data Structures
Uses CMake lit configuration helpers, feature variables, conditional project/tool checks, and test target setup.

## Control Flow
CMake prepares site configuration and lit targets, conditionally enabling subdirectories according to available projects and tools.

## Dependencies
Depends on LLVM CMake/lit infrastructure and configured project availability.

## Integration Points
Top-level integration point for the `cross-project-tests` tree, including debug-info tests in this work item.

## Risks
Partial builds can disable or misconfigure sub-suites if tool/project variables are absent.

## Test/Build Signals
Build signal is successful CMake configuration of cross-project lit targets and site files.
