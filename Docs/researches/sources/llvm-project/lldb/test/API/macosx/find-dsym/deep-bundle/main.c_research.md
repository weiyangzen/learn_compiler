# Research: sources/llvm-project/lldb/test/API/macosx/find-dsym/deep-bundle/main.c

## Purpose
This native fixture supports the `find-dsym/deep-bundle` LLDB API test. It creates the runtime symbols, Mach-O metadata, thread/register state, process behavior, or simple callable surface that the corresponding LLDB test inspects.

## Important APIs/Data Structures
- `int main(int argc, const char **argv)`
- `int setup_is_complete = 0`

## Control Flow
The fixture is intentionally small and deterministic. Entry points or exported helper functions initialize local state, call into companion libraries when present, trigger breakpoints or faults via comments/known lines, and return simple values so LLDB can inspect process state. Important calls and assembly markers include:
- `sprintf`
- `system`
- `fopen`
- `fclose`
- `sleep`
- `foo`

## Dependencies
- `#include <MyFramework/MyFramework.h>`
- `#include <unistd.h>`
- `#include <stdio.h>`
- `#include <stdlib.h>`

## Integration Points
The file is consumed by the `find-dsym/deep-bundle` Makefile or paired Python test. Its symbols, source lines, globals, strings, Mach-O load commands, inline assembly, or deliberate runtime effects are the observable surface that LLDB steps through, breaks on, saves into a core file, or queries through SB APIs. Notable string literals include:
- `/bin/rm -rf %s/MyFramework %s/MyFramework.framework %s/MyFramework.framework.dSYM`
- `w`

## Risks
Behavior can depend on compiler optimization, target architecture, Darwin headers, Mach-O layout, codesigning, and whether symbols/debug info are preserved. Inline assembly and Mach-specific APIs are especially fragile across CPU families and OS versions. Small source-line changes may also invalidate breakpoint-by-line expectations in the paired tests.

## Test and Build Signals
The main build signal is successful compilation of this `.c` file through the local test Makefile. Runtime success is observed indirectly by the paired LLDB Python test through breakpoints, process state, image/module lists, register reads, expression evaluation, core-file contents, or expected return/output values.
