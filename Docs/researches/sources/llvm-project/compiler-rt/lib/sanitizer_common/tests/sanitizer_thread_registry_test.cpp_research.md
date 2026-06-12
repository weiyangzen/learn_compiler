# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_thread_registry_test.cpp

## Purpose
This file validates `ThreadRegistry`, including thread lifecycle accounting, quarantine reuse, concurrent registration, and thread-history printing.

## Important APIs/Data Structures
It defines a low-level allocator-backed `GetThreadContext`, constants for max threads/quarantine, helper predicates, and a `TestThreadContext` derived from `ThreadContextBase`. It uses `ThreadRegistry`, `ThreadContextBase`, stack depot/trace types, and thread history APIs.

## Control Flow
Single-threaded tests create, start, finish, join, detach, name, search, and reuse thread contexts with and without quarantine. The threaded test creates shards of worker threads that register/start/join through the registry concurrently. A final test captures printed thread history and checks expected substrings.

## Dependencies
The file depends on thread registry/history headers, sanitizer common, stack depot/stacktrace, pthread wrappers, GoogleTest, GoogleMock, and STL vectors/iostream.

## Integration Points
ThreadRegistry underpins sanitizer thread state, report attribution, leak roots, and history diagnostics.

## Risks
The test depends on global static counters and allocator state. Concurrent shard counts and quarantine size assumptions make it sensitive to registry policy changes.

## Test/Build Signals
Passing indicates registry lifecycle transitions, search/enumeration, quarantine reuse, concurrent access, and history output work for the covered scenarios.
