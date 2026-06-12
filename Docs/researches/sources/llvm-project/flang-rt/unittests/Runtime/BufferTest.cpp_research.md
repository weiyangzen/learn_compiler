# Research: sources/llvm-project/flang-rt/unittests/Runtime/BufferTest.cpp

## Purpose
Tests the `FileFrame` buffering layer used by runtime external I/O.

## Important APIs/data structures
Defines `Store`, a test file object inheriting `FileFrame<Store, tinyBufferSize>`, with in-memory `Read` and `Write` methods. Helpers `ChunkSize` and `ValueFor` generate uneven chunk sizes and deterministic byte contents.

## Control flow
The test writes a 64 KiB in-memory store through frame writes using varied chunk lengths, fills each frame with computed byte values, flushes, resets the expected read offset, then reads back matching chunks through `ReadFrame` and validates every byte.

## Dependencies
Depends on runtime buffer internals, `CrashHandlerFixture`, GoogleTest, C string/memory headers, and `IoErrorHandler`/`Terminator` from runtime I/O support.

## Integration points
Included in `RuntimeTests`; validates the buffering primitive used under `ExternalFileUnit` before higher-level formatted/unformatted I/O logic.

## Risks
The fake store enforces strictly sequential accesses, so it is strong for sequential buffering but does not cover random positioning or asynchronous file APIs.

## Test/build signals
Failures identify frame size, offset, or flush/readback regressions in `FileFrame`.
