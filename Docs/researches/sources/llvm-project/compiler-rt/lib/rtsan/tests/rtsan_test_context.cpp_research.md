# Research: sources/llvm-project/compiler-rt/lib/rtsan/tests/rtsan_test_context.cpp

## Purpose
Unit-tests the RTSan `Context` depth-state model for realtime and bypass tracking.

## Important APIs/Data Structures
Defines fixture `TestRtsanContext`, creates local `Context` objects, and checks `RealtimePush`, `RealtimePop`, `BypassPush`, `BypassPop`, `InRealtimeContext`, and `IsBypassed`.

## Control Flow
The fixture initializes RTSan. Tests cover default false state, single push/pop behavior, and nested state sequences where depth remains active until the last pop.

## Dependencies
Depends on `rtsan_test_utilities.h`, `rtsan/rtsan.h`, `rtsan/rtsan_context.h`, and gtest/gMock matchers.

## Integration Points
Built into the non-instrumented RTSan test binary and validates the context object used by runtime public APIs and assertion checks.

## Risks
Tests do not cover underflow from extra pop calls or real pthread TLS context allocation through `GetContextForThisThread`. They validate local objects rather than cross-thread isolation.

## Test/Build Signals
Passing tests confirm basic depth semantics for both realtime and bypass counters.

