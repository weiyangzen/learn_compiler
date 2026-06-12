# Research: sources/llvm-project/lldb/test/API/macosx/queues/main.c

## Purpose
This native fixture supports the `queues` LLDB API test. It creates the runtime symbols, Mach-O metadata, thread/register state, process behavior, or simple callable surface that the corresponding LLDB test inspects.

## Important APIs/Data Structures
- `int main (int argc, const char **argv)`

## Control Flow
The fixture is intentionally small and deterministic. Entry points or exported helper functions initialize local state, call into companion libraries when present, trigger breakpoints or faults via comments/known lines, and return simple values so LLDB can inspect process state. Important calls and assembly markers include:
- `doing_the_work_1`
- `atomic_fetch_add`
- `sleep`
- `submit_work_1a`
- `dispatch_async_f`
- `submit_work_1b`
- `doing_the_work_2`
- `submit_work_2`
- `doing_the_work_3`
- `submit_work_3`
- `stopper`
- `dispatch_queue_create`
- `dispatch_async`
- `dispatch_get_global_queue`
- `pthread_setname_np`
- `atomic_load`

## Dependencies
- `#include <stdatomic.h>`
- `#include <string.h>`
- `#include <unistd.h>`
- `#include <dispatch/dispatch.h>`
- `#include <pthread.h>`

## Integration Points
The file is consumed by the `queues` Makefile or paired Python test. Its symbols, source lines, globals, strings, Mach-O load commands, inline assembly, or deliberate runtime effects are the observable surface that LLDB steps through, breaks on, saves into a core file, or queries through SB APIs. Notable string literals include:
- `com.apple.work_submittor_1`
- `com.apple.work_submittor_and_quit_2`
- `com.apple.work_submittor_3`
- `com.apple.work_performer_1`
- `com.apple.work_performer_2`
- `com.apple.work_performer_3`
- `user initiated QoS`
- `user interactive QoS`
- `default QoS`
- `utility QoS`
- `background QoS`

## Risks
Behavior can depend on compiler optimization, target architecture, Darwin headers, Mach-O layout, codesigning, and whether symbols/debug info are preserved. Inline assembly and Mach-specific APIs are especially fragile across CPU families and OS versions. Small source-line changes may also invalidate breakpoint-by-line expectations in the paired tests.

## Test and Build Signals
The main build signal is successful compilation of this `.c` file through the local test Makefile. Runtime success is observed indirectly by the paired LLDB Python test through breakpoints, process state, image/module lists, register reads, expression evaluation, core-file contents, or expected return/output values.
