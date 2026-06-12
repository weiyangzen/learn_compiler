# Research: sources/linux/include/uapi/linux/hw_breakpoint.h

## Purpose
This header defines generic hardware breakpoint type bits for UAPI consumers. It identifies execute, write, and read breakpoint/watchpoint modes used by performance-event and debugging interfaces.

## Important APIs and Data Structures
The relevant constants are `HW_BREAKPOINT_EMPTY`, `HW_BREAKPOINT_R`, `HW_BREAKPOINT_W`, `HW_BREAKPOINT_RW`, `HW_BREAKPOINT_X`, and `HW_BREAKPOINT_INVALID`. They encode allowed access-type combinations.

## Control Flow
There is no executable code. User space selects a breakpoint type, passes it to a kernel debugging/perf interface, and the kernel validates whether the requested access type is supported by the architecture.

## Dependencies
The header is self-contained.

## Integration Points
It integrates with perf hardware breakpoint setup and ptrace/debugger code that describes watchpoint trigger access.

## Risks
Architectures differ in supported combinations and alignment/length constraints. Callers must not treat `HW_BREAKPOINT_INVALID` as a usable type and must handle kernel rejection of otherwise defined combinations.

## Test and Build Signals
Build signals include debugger/perf tools compiling with the constants. Runtime signals include successful execute or data watchpoint setup and expected fault/event delivery on matching access.
