# Research: sources/llvm-project/lldb/test/Shell/Unwind/Inputs/unaligned-pc-sigbus.c

## Purpose
Signal fixture that deliberately calls an unaligned function pointer to produce SIGBUS-like behavior.

## Important APIs/Data Structures
Defines `sigbus_handler`, `target_function`, and `main`; `main` stores a function pointer in a union with `uintptr_t`, sets the low bit, and calls it.

## Control Flow
The program installs a SIGBUS handler that exits with 47, corrupts the function pointer alignment, and calls through it. Parent tests inspect signal behavior or unaligned PC handling.

## Dependencies
Uses `<signal.h>`, `<stdint.h>`, `<unistd.h>`, and target support for unaligned function-pointer traps.

## Integration Points
Feeds LLDB tests around signal delivery, PC normalization, and unwinding from faulting unaligned control transfers.

## Risks
Platform behavior differs; some architectures may not SIGBUS on this construct or may handle low-bit function pointers specially.

## Test/Build Signals
No local RUN lines; parent tests build/run and validate the signal/debugger outcome.
