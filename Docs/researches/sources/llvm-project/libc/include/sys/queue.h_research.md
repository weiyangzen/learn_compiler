# Research: sources/llvm-project/libc/include/sys/queue.h

## Purpose
`sources/llvm-project/libc/include/sys/queue.h` is LLVM libc's BSD `sys/queue.h` shim. It exposes the queue macro family by including the centralized macro fragment rather than defining list/tail-queue mechanics in this wrapper.

## Important APIs/Data Structures
The public API is the macro set provided by `../llvm-libc-macros/sys-queue-macros.h`; this file itself only contributes the `SYS_QUEUE_H` include guard and the include directive.

## Control Flow
Control flow is pure preprocessing: once `SYS_QUEUE_H` is absent, the wrapper includes the macro fragment and closes the guard. No runtime code, inline functions, or local data structures are defined here.

## Dependencies
It depends directly on `../llvm-libc-macros/sys-queue-macros.h`, which owns the actual BSD queue declarations/macros.

## Integration Points
Generated or installed libc headers expose this wrapper to C/C++ users expecting `<sys/queue.h>`, while keeping macro definitions shared with the rest of LLVM libc's macro-header layout.

## Risks
The main risk is that the wrapper and macro fragment diverge: users see a valid header name but miss expected queue macros if the include path or installed macro fragment is wrong.

## Test/Build Signals
Build signals are successful preprocessing of `<sys/queue.h>` and installation with the macro fragment. Test signals are compile-only checks using representative queue macros from the included fragment.
