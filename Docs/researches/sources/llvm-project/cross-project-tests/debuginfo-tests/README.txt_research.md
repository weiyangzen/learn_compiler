# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/README.txt

## Purpose
Documents the purpose and expected setup for cross-project debug-info tests.

## Important APIs/Data Structures
Describes concepts rather than code APIs: lit RUN lines, Dexter tests, debugger requirements, and cross-project placement.

## Control Flow
Readers use it to understand how the debuginfo test tree is organized and why tests live outside a single project.

## Dependencies
Depends on the surrounding lit, clang, LLVM tools, LLDB/dbgeng, and Dexter infrastructure for context.

## Integration Points
Human-facing integration guide for the debug-info suite.

## Risks
Documentation can drift from actual lit configuration and supported debugger combinations.

## Test/Build Signals
No direct build signal; it should align with the runnable test behavior nearby.
