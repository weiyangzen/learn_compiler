# Research: sources/llvm-project/lldb/test/API/functionalities/inferior-crashing/TestInferiorCrashingStep.py

## Purpose
Extends inferior-crashing coverage to stepping behavior before and after a segfault.

## Important APIs and Data Structures
`CrashingInferiorStepTestCase` uses the same crash helpers as the base crash test plus `next`, breakpoint-before-crash setup, expression checks after stepping, and process-launched assertions.

## Control Flow
Tests cover direct crash handling, post-crash register/expression access, stepping from a breakpoint into the crash, and platform-gated expression behavior after stepping through a fault.

## Dependencies
Depends on LLDB test APIs, the local Makefile, and the listed crashing `main.c`.

## Integration Points
Connects stepping control, crash recognition, post-crash expression evaluation, and register reads.

## Risks
Some platforms terminate the inferior after stepping past a segfault; skip and expected-failure decorators encode those differences.

## Test and Build Signals
Passing means LLDB reports the breakpoint, steps to the crash, and remains as usable as the platform contract allows.
