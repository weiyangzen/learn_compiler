# Research: sources/linux/arch/sparc/include/asm/intr_queue.h

## Purpose
Provides register offsets for the sun4v interrupt queues accessed through `ASI_QUEUE`.

## Important APIs/Data Structures
- Macro offsets for CPU mondo, device mondo, resumable error mondo, and non-resumable error mondo queue head/tail registers.
- No structs or functions; this is a pure register map header.

## Control Flow
Low-level queue-management code adds these offsets to the queue ASI base and then reads or writes head/tail state while processing delivered mondos or error events.

## Dependencies
- Implicitly depends on SPARC64 ASI queue access code.
- Often paired with hypervisor queue configuration constants from `hypervisor.h`.

## Integration Points
Interrupt receive paths and queue-drain logic use these offsets when synchronizing software-visible queue pointers with hardware state.

## Risks
Any offset mistake would corrupt queue management and could lose interrupts or mis-handle error mondos. Because there is no type structure, call sites must supply the correct ASI and width.

## Test/Build Signals
Build signal is inclusion by SPARC64 interrupt code. Runtime signal is correct mondo queue draining without stuck head/tail pointers.
