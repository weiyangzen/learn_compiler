# Research: sources/gcc/libgo/misc/cgo/test/cthread_windows.c

## Purpose
This file tests calling exported Go functions from foreign C-created threads. It creates multiple native threads that repeatedly invoke the Go export `Add`, exercising thread attachment and callback safety.

## Important APIs/Data Structures
The visible APIs are `doAdd` and the worker routine `addThread`, using Windows `_beginthreadex`, `WaitForSingleObject`, and `CloseHandle`. The shared input is just the `max` counter passed by address to each thread, while `Add` is provided by the Go side through `_cgo_export.h`.

## Control Flow
`doAdd` clamps the requested thread count to a fixed maximum, spawns worker threads, and waits for all of them to finish. Each worker loops from `0` to `max-1` and calls the exported Go function on each iteration.

## Dependencies
It depends on the host threading library for the platform branch and on a cgo-generated `Add` export. The Windows version also depends on correct handle cleanup to avoid leaking thread objects.

## Integration Points
The file is part of the cgo thread tests, where Go code checks whether exported functions can be called safely from threads not originally created by the Go runtime.

## Risks
Passing `&max` to all threads is safe here because `doAdd` waits for completion, but it would be fragile if the function returned early. The fixed `MaxThread` cap and lack of detailed error handling keep the fixture simple but narrow the scenarios it covers.

## Test/Build Signals
The natural validation path is the cgo test that compiles this fixture and checks the cross-language behavior it encodes.
