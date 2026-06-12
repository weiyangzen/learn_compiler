# Research: sources/linux/include/trace/events/exceptions.h

## Purpose
This header defines the `exceptions` trace system for page fault events. It provides separate tracepoints for user and kernel page faults while sharing the same payload layout.

## Important APIs/data structures
The event class `exceptions` accepts a fault `address`, `struct pt_regs *regs`, and an architecture-specific `error_code`. It records the fault address, the instruction pointer obtained with `instruction_pointer(regs)`, and the raw error code. Concrete events are `page_fault_user` and `page_fault_kernel`.

## Control flow
Callers pass the faulting address and register state into the appropriate user or kernel event. `TP_fast_assign` snapshots the address and instruction pointer at fault time, and `TP_printk` prints both as symbolized pointers with the error code in hexadecimal.

## Dependencies
The header includes `<linux/tracepoint.h>` and depends on architecture support for `struct pt_regs` and `instruction_pointer()`. It uses standard trace macros and `%ps` symbol formatting.

## Integration points
Architecture page-fault handlers can call the user or kernel tracepoint to expose fault timing and location under the `exceptions` trace system. The tracepoints integrate with perf/ftrace analysis of memory faults, bad accesses, demand paging, and kernel fault debugging.

## Risks
The meaning of `error_code` is architecture-specific, so generic consumers need arch context before interpreting bits. Symbolized pointer output can be affected by kallsyms and pointer visibility policy. The event is intentionally minimal and does not include VMA, task, or resolution data.

## Test/build signals
Build signals come from architectures that include this trace header in their page-fault handling code. Runtime checks can enable `exceptions:page_fault_user` and `exceptions:page_fault_kernel`, trigger user faults and controlled kernel faults, and verify that address/IP/error_code fields are populated.
