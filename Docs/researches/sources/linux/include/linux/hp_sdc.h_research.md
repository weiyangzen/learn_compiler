# Research: sources/linux/include/linux/hp_sdc.h

## Purpose
This header defines the HP i8042 System Device Controller interface, command/status constants, IRQ hooks, transaction descriptors, and controller state.

## Important APIs/Data Structures
It declares `hp_sdc_irqhook`, IRQ request/release APIs, `hp_sdc_transaction`, enqueue/dequeue APIs, many SDC action/status/register/command macros, and `hp_i8042_sdc` containing locks, IRQ lines, I/O ports, interrupt masks, transaction queue, hooks, architecture device pointer, timer, and tasklet.

## Control Flow
Clients install timer/HIL/cooked IRQ hooks and enqueue transactions made of action-coded command/data sequences. The controller ISR/tasklet processes reads/writes, raises semaphores or callbacks, and tracks timeouts/dead actions.

## Dependencies
It includes interrupt, types, time, timer, and architecture-specific device headers for HPPA or m68k.

## Integration Points
HP SDC supports HIL MLC, keyboard, timer/RTC/beeper, and legacy HP workstation input infrastructure.

## Risks
The transaction action encoding is driver-specific and has invalid combinations, such as data input plus dealloc in one act. Fixed queue length, IRQ/tasklet locking, and architecture `#error` gating are notable constraints.

## Test/Build Signals
Build only on supported HPPA/m68k paths. Runtime validation should cover IRQ hook registration, HIL command transfer, keyboard cooked events, timer interrupts, transaction timeout, and dequeue handling.
