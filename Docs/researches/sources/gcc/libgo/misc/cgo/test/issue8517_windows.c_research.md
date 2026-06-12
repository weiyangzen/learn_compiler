# Research: sources/gcc/libgo/misc/cgo/test/issue8517_windows.c

## Purpose
This Windows-specific fixture checks for handle leaks when repeated callbacks cross from a foreign thread into Go.

## Important APIs/Data Structures
The key APIs are `testHandleLeaks`, `testHandleLeaksFunc`, `CreateThread`, `WaitForSingleObject`, `CloseHandle`, and the Go callback `testHandleLeaksCallback`.

## Control Flow
The top-level helper spawns one Windows thread, the worker calls back into Go 100 times, and the parent waits for completion and closes the thread handle.

## Dependencies
It depends on Win32 threading APIs and a cgo-generated callback symbol.

## Integration Points
It integrates with the issue 8517 regression test aimed at ensuring runtime thread attachment does not leak kernel handles on Windows.

## Risks
Because it uses only one thread and manual handle management, it can miss subtler leak paths, but any missing `CloseHandle` or bad callback attachment tends to show up quickly here.

## Test/Build Signals
The natural validation path is the cgo test that compiles this fixture and checks the cross-language behavior it encodes.
