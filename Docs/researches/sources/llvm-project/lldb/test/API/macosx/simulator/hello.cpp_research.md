# Research: sources/llvm-project/lldb/test/API/macosx/simulator/hello.cpp

## Purpose
This native fixture supports the `simulator` LLDB API test. It creates the runtime symbols, Mach-O metadata, thread/register state, process behavior, or simple callable surface that the corresponding LLDB test inspects.

## Important APIs/Data Structures
- `static void print_pid() { fprintf(stderr, "PID: %d\n", getpid()); }`
- `static void sleep() { std::this_thread::sleep_for(std::chrono::seconds(10)); }`
- `int main(int argc, char **argv)`

## Control Flow
The fixture is intentionally small and deterministic. Entry points or exported helper functions initialize local state, call into companion libraries when present, trigger breakpoints or faults via comments/known lines, and return simple values so LLDB can inspect process state. Important calls and assembly markers include:
- `print_pid`
- `fprintf`
- `getpid`
- `sleep`
- `sleep_for`
- `seconds`
- `puts`

## Dependencies
- `#include <stdio.h>`
- `#include <thread>`
- `#include <unistd.h>`

## Integration Points
The file is consumed by the `simulator` Makefile or paired Python test. Its symbols, source lines, globals, strings, Mach-O load commands, inline assembly, or deliberate runtime effects are the observable surface that LLDB steps through, breaks on, saves into a core file, or queries through SB APIs. Notable string literals include:
- `PID: %d\n`
- `break here\n`

## Risks
Behavior can depend on compiler optimization, target architecture, Darwin headers, Mach-O layout, codesigning, and whether symbols/debug info are preserved. Inline assembly and Mach-specific APIs are especially fragile across CPU families and OS versions. Small source-line changes may also invalidate breakpoint-by-line expectations in the paired tests.

## Test and Build Signals
The main build signal is successful compilation of this `.cpp` file through the local test Makefile. Runtime success is observed indirectly by the paired LLDB Python test through breakpoints, process state, image/module lists, register reads, expression evaluation, core-file contents, or expected return/output values.
