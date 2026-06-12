# Research: sources/gcc/libgo/go/runtime/testdata/testprogcgo/bigstack_windows.c

## Purpose
This file drives a Windows callback test that deliberately uses a much larger-than-default stack. It exists to validate that callbacks from a large native stack into Go behave correctly both when linked directly and when compiled into a DLL.

## Important APIs/Data Structures
- Windows threading APIs: `CreateThread`, `WaitForSingleObject`, `HANDLE`, `DWORD`, `LPVOID`.
- `callback` typedef for the Go-supplied function pointer shape.
- Static state:
  - `STACK_SIZE = 16<<20`
  - `bigStackCallback`, a global function pointer used by the worker thread
- Helper functions:
  - `useStack(int bytes)` recursively consumes stack in 64 KiB chunks.
  - `threadEntry` starts stack consumption and invokes the callback.
  - `bigStack(callback *cb)` sets global state and creates the large-stack thread.

## Control Flow
`bigStack` stores the callback pointer and creates a Windows thread with a 16 MiB reserved stack. The thread starts in `threadEntry`, which calls `useStack(STACK_SIZE - (128<<10))`. `useStack` recursively allocates a 64 KiB local buffer per frame until the requested depth is reached, then invokes the callback with a pointer into the deepest frame. If thread creation fails, the function prints an error and exits.

## Dependencies
- `<windows.h>` and `<stdio.h>`.
- The fallback define for `STACK_SIZE_PARAM_IS_A_RESERVATION` handles SDK variability.
- A consumer supplying the `callback` function, typically via Go/cgo.

## Integration Points
- Used by runtime callback tests to force entry from an unusually deep Windows-native stack.
- Shared between direct-link and DLL test scenarios, as described in the file comment.
- The callback pointer is the handoff from Windows threading back into Go-aware test code.

## Risks
- Uses global callback state, so it is not safe for concurrent independent invocations.
- Recursive 64 KiB stack growth is intentionally aggressive; test behavior depends on Windows stack reservation semantics.
- `exit(1)` on `CreateThread` failure makes this helper process-fatal instead of report-oriented.
- The callback receives a pointer to stack memory, so misuse after the callback returns would be invalid.

## Test/Build Signals
- Comments explicitly tie the file to `TestBigStackCallbackCgo` and `TestBigStackCallbackSyscall`.
- The large reserved stack and recursive stack consumption make the test intent unambiguous: stress stack size and callback transitions, not business logic.
