# Research: sources/llvm-project/lldb/source/Utility/State.cpp

## Purpose
Implements small state/permission helper functions for LLDB enums. It converts process states and memory permissions to display strings and classifies states as running or stopped.

## Important APIs/Data Structures
Functions are `StateAsCString(StateType)`, `GetPermissionsAsCString(uint32_t)`, `StateIsRunningState(StateType)`, and `StateIsStoppedState(StateType, bool must_exist)`. They operate on `StateType` and permission bit masks.

## Control Flow
Each function uses switch-based classification. Running states include attaching, launching, running, and stepping. Stopped states include stopped, crashed, and suspended; unloaded and exited are stopped only when `must_exist` is false.

## Dependencies
Includes `lldb/Utility/State.h` and LLDB enum definitions through that header.

## Integration Points
Process control, event reporting, command output, and memory region display can call these helpers to avoid duplicated enum string/classification logic.

## Risks
New `StateType` or permission bits must update these switches. Unknown permissions return `"???"`, and unknown states return `"unknown"`, which can hide incomplete enum coverage unless tests catch it.

## Test/Build Signals
Tests should verify every known state string, running/stopped classification including `must_exist`, and all permission bit combinations from none through rwx.
