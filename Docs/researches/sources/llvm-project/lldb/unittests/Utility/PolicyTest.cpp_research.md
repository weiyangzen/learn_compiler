# Research: sources/llvm-project/lldb/unittests/Utility/PolicyTest.cpp

## Purpose
Tests LLDB policy presets, per-thread policy stack behavior, RAII guards, capabilities, and textual dumps.

## Important APIs/Data Structures
Uses `Policy`, `Policy::View`, `Policy::Capabilities`, `PolicyStack`, `PolicyStack::Guard`, and `StreamString`.

## Control Flow
Preset tests compare public/private/running-expression capabilities. Stack tests push and pop policies, verify nested guard restoration, confirm a pushed policy is thread-local by checking another thread sees default public state, and assert exact dump text for public/private policies plus stack depth and entries.

## Dependencies
Depends on `lldb/Utility/Policy.h`, `StreamString.h`, `<thread>`, and GTest.

## Integration Points
Policy controls whether LLDB operations may evaluate expressions, run threads, invoke breakpoint actions, or load frame providers/recognizers.

## Risks
Stack state must be restored after tests; unmatched push/pop would contaminate later tests. Dump output is exact-string sensitive.

## Test/Build Signals
Part of `UtilityTests`; failures indicate capability defaults, thread-local stack behavior, RAII restoration, or formatting changed.
