# Research: sources/llvm-project/lldb/test/API/macosx/mte/main.c

## Purpose
This native fixture supports the `mte` LLDB API test. It creates the runtime symbols, Mach-O metadata, thread/register state, process behavior, or simple callable surface that the corresponding LLDB test inspects.

## Important APIs/Data Structures
- `static void my_free(void *ptr) { free(ptr); }`
- `static void deallocate(void *ptr) { my_free(ptr); }`
- `static void touch_memory(uint8_t *ptr) { ptr[7] = 1; } // invalid access`
- `static void modify(uint8_t *ptr) { touch_memory(ptr); }`
- `int main()`
- `uint8_t *ptr = allocate()`

## Control Flow
The fixture is intentionally small and deterministic. Entry points or exported helper functions initialize local state, call into companion libraries when present, trigger breakpoints or faults via comments/known lines, and return simple values so LLDB can inspect process state. Important calls and assembly markers include:
- `my_malloc`
- `malloc`
- `allocate`
- `my_free`
- `free`
- `deallocate`
- `touch_memory`
- `modify`
- `strncpy`

## Dependencies
- `#include <malloc/malloc.h>`
- `#include <stdio.h>`
- `#include <stdlib.h>`
- `#include <string.h>`

## Integration Points
The file is consumed by the `mte` Makefile or paired Python test. Its symbols, source lines, globals, strings, Mach-O load commands, inline assembly, or deliberate runtime effects are the observable surface that LLDB steps through, breaks on, saves into a core file, or queries through SB APIs. Notable string literals include:
- `Hello`
- `World`

## Risks
Behavior can depend on compiler optimization, target architecture, Darwin headers, Mach-O layout, codesigning, and whether symbols/debug info are preserved. Inline assembly and Mach-specific APIs are especially fragile across CPU families and OS versions. Small source-line changes may also invalidate breakpoint-by-line expectations in the paired tests.

## Test and Build Signals
The main build signal is successful compilation of this `.c` file through the local test Makefile. Runtime success is observed indirectly by the paired LLDB Python test through breakpoints, process state, image/module lists, register reads, expression evaluation, core-file contents, or expected return/output values.
