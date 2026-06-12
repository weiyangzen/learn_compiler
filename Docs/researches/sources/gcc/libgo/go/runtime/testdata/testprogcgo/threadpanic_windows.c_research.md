# Research: sources/gcc/libgo/go/runtime/testdata/testprogcgo/threadpanic_windows.c

## Purpose
This Windows counterpart to the Unix helper creates a native Windows thread that immediately calls a Go function expected to panic. It validates panic behavior for Go code entered from a C-created Windows thread.

## Important APIs/Data Structures
- External Go function declaration: `gopanic(void)`
- Thread entry: `die(void* x)` with `__stdcall` calling convention
- Starter: `start(void)`
- Windows CRT threading API: `_beginthreadex`

## Control Flow
`start` invokes `_beginthreadex` with `die` as the thread entry. `die` calls `gopanic()` and returns `0`. If `_beginthreadex` indicates failure according to this helper’s check, `start` prints a diagnostic message.

## Dependencies
- `<process.h>`, `<stdlib.h>`, `<stdio.h>`
- Exported Go function `gopanic`
- Windows CRT threading conventions

## Integration Points
- Used by runtime cgo tests to exercise Go panic handling on a non-Go Windows thread.
- Complements the Unix-specific implementation so the same Go test concept can run across platforms with native thread APIs.

## Risks
- The file never joins or closes the created thread handle, so the surrounding test must tolerate that lifecycle.
- The success check appears fragile because `_beginthreadex` returns a handle value; correctness depends on the expected failure convention in this test environment.
- Cross-boundary panic behavior is sensitive to runtime initialization and thread attachment.

## Test/Build Signals
- OS-specific thread API usage and the mirrored Unix helper indicate deliberate platform coverage of the same runtime scenario.
- The file is narrowly scoped to starting the foreign thread; all assertions live in the surrounding Go test harness.
