# Research: sources/llvm-project/bolt/test/runtime/X86/rethrow.cpp

## Purpose
This C++ runtime test verifies that BOLT preserves exception propagation and destructor execution when function splitting and EH splitting are enabled.

## Important APIs/data structures
It defines `erringFunc`, `libCallA`, `libCallB`, `handleEventA`, `handleEventB`, `EventGen`, `TerminateException`, `runEventLoop`, `CleanUp`, and `main`. The important data structures are the event generator state and exception hierarchy.

## Control flow
`main` constructs `CleanUp`, runs an event loop, and catches termination. The loop dispatches events to handlers; one handler catches and rethrows, one handles locally, and event zero throws `TerminateException`, causing cleanup and final handling.

## Dependencies
The test depends on `%clang++`, the C++ runtime, BOLT splitting options, and `FileCheck`.

## Integration points
It targets BOLT `--split-functions --split-strategy=randomN --split-all-cold --split-eh` with a fixed seed.

## Risks
Incorrect EH range updates or split landing pads can lose rethrows, skip destructors, or alter catch ordering. The expected output sequence is sensitive to the `EventGen` decrement logic.

## Test/build signals
The bolted binary must print the exact nine-line sequence ending with `Cleanup` and `Terminated!`.
