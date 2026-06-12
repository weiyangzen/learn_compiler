# Research: sources/gcc/libgo/misc/cgo/test/issue6997_linux.c

## Purpose
This Linux-only fixture tests thread cancellation behavior relevant to signal-handling and callback interactions.

## Important APIs/Data Structures
The important APIs are `StartThread`, `CancelThread`, and the worker `threadfunc`, all built on `pthread_create`, `pthread_cancel`, and `pthread_join`.

## Control Flow
The worker loops forever sleeping, `StartThread` records the created thread in a static variable, and `CancelThread` cancels and joins it, returning whether the join result equals `PTHREAD_CANCELED`.

## Dependencies
It depends on POSIX threads and excludes Android via build tags. The test assumes standard pthread cancellation semantics.

## Integration Points
It integrates with issue 6997 coverage, where Go/runtime signal logic interacted badly with special Linux thread states and cancellation behavior.

## Risks
Because cancellation semantics vary by environment and are notoriously timing-sensitive, this fixture is vulnerable to libc differences and hangs if the thread stops being cancellation points friendly.

## Test/Build Signals
The natural validation path is the cgo test that compiles this fixture and checks the cross-language behavior it encodes.
