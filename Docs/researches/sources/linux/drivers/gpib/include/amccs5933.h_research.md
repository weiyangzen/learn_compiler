# Research: sources/linux/drivers/gpib/include/amccs5933.h

## Purpose
This header defines AMCC S5933 PCI mailbox and interrupt register offsets plus helper macros for selecting mailbox bytes.

## Important APIs/data structures
It declares mailbox-related register offsets `MBEF_REG`, `INTCSR_REG`, and `BMCSR_REG`. Inline helpers compute incoming mailbox register offsets and select incoming/outgoing mailbox bytes and mailbox numbers. Bit constants describe outgoing-empty and incoming-full interrupt enables/status, asserted interrupt status, and mailbox flag reset.

## Control flow
There is no driver flow in this header. Consumers use these constants to read/write S5933 mailbox registers and acknowledge or enable interrupts.

## Dependencies
The file relies on the including context for C integer types. It has no include guard and uses `extern inline` definitions, so compiler/linkage behavior depends on the kernel's inline semantics.

## Integration points
The header is part of the shared GPIB include set for PCI bridge chips. Listed source files do not show a direct consumer, but it is intended for board drivers that talk to an AMCC S5933 bridge rather than directly to a GPIB controller.

## Risks
`extern inline` in headers can be sensitive to compiler mode if not matched to kernel conventions. Mailbox selector helpers silently mask byte/mailbox indexes to two bits, which can hide invalid caller input.

## Test/build signals
The primary signal is successful compilation in any driver that includes it. Hardware validation requires mailbox interrupt enable, interrupt clear, and mailbox byte selection to behave as expected on S5933-backed boards.
