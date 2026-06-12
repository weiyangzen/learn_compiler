# Research: sources/linux/arch/hexagon/kernel/kgdb.c

## Purpose
This file provides Hexagon architecture support for KGDB. It maps the architecture register file into GDB’s register protocol, handles breakpoint and single-step state, and plugs Hexagon traps into the generic KGDB core.

## Important APIs/Data Structures
The central data structure is `dbg_reg_def[]`, which maps GDB register slots onto offsets within `struct pt_regs`. The file defines architecture callbacks for converting registers to and from the GDB packet format, managing single-step state, and reacting to exception notifications, all keyed around `GDB_SIZEOF_REG` and Hexagon register ordering.

## Control Flow
On a debug exception, KGDB uses this file’s register definitions and callbacks to serialize the stopped CPU context, process commands such as step and continue, and restore state before resuming. A notifier registered at low priority ensures the KGDB backend sees traps after other notifiers have had a chance to run.

## Dependencies
It depends on KGDB core headers, scheduler and task-stack accessors, and the architecture register layout from `struct pt_regs`. It also relies on trap delivery and single-step bits defined in the Hexagon register helpers.

## Integration Points
`kernel/Makefile` includes this file behind `CONFIG_KGDB`, and it integrates tightly with `registers.h`, `ptrace.c`, and `traps.c` because all three share assumptions about register numbering and debug exceptions. User-visible debugger behavior depends on this mapping being correct.

## Risks
Any mismatch between `dbg_reg_def[]` and the real saved-register layout corrupts debugging sessions and can break continue or single-step in subtle ways. Because KGDB runs in exception context, even small logic errors can deadlock or crash an already-faulting system.

## Test/Build Signals
The first signal is successful compile and link when `CONFIG_KGDB` is enabled. Functional validation requires breakpoint, register-read/write, continue, and single-step behavior through a KGDB session on Hexagon hardware or its VM environment.
