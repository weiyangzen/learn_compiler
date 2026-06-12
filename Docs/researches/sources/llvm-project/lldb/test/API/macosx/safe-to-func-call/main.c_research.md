# Research: sources/llvm-project/lldb/test/API/macosx/safe-to-func-call/main.c

## Purpose
This native fixture supports the `safe-to-func-call` LLDB API test. It creates the runtime symbols, Mach-O metadata, thread/register state, process behavior, or simple callable surface that the corresponding LLDB test inspects.

## Important APIs/Data Structures
- `void stopper ()`
- `int main ()`

## Control Flow
The fixture is intentionally small and deterministic. Entry points or exported helper functions initialize local state, call into companion libraries when present, trigger breakpoints or faults via comments/known lines, and return simple values so LLDB can inspect process state. Important calls and assembly markers include:
- `select_thread`
- `pthread_setname_np`
- `FD_SET`
- `select`
- `stopper`
- `sleep`
- `pthread_create`

## Dependencies
- `#include <sys/time.h> // work around module map issue with iOS sdk, <rdar://problem/35159346>`
- `#include <sys/select.h>`
- `#include <stdio.h>`
- `#include <pthread.h>`
- `#include <unistd.h>`

## Integration Points
The file is consumed by the `safe-to-func-call` Makefile or paired Python test. Its symbols, source lines, globals, strings, Mach-O load commands, inline assembly, or deliberate runtime effects are the observable surface that LLDB steps through, breaks on, saves into a core file, or queries through SB APIs. Notable string literals include:
- `select thread`
- `main thread`

## Risks
Behavior can depend on compiler optimization, target architecture, Darwin headers, Mach-O layout, codesigning, and whether symbols/debug info are preserved. Inline assembly and Mach-specific APIs are especially fragile across CPU families and OS versions. Small source-line changes may also invalidate breakpoint-by-line expectations in the paired tests.

## Test and Build Signals
The main build signal is successful compilation of this `.c` file through the local test Makefile. Runtime success is observed indirectly by the paired LLDB Python test through breakpoints, process state, image/module lists, register reads, expression evaluation, core-file contents, or expected return/output values.
