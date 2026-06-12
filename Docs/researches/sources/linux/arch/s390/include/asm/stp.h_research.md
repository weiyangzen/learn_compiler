# Research: sources/linux/arch/s390/include/asm/stp.h

## Purpose

Defines the s390 Server Time Protocol control blocks and exported probes used by platform time-synchronization code.

## Important APIs/Data Structures

- Primary data structures: `struct stp_irq_parm`, `struct stp_sstpi`, `struct stp_tzib`, `struct stp_tcpib`, `struct stp_lsoib`, `struct stp_stzi`.
- Key macros/constants: `__S390_STP_H`, `STP_OP_SYNC`, `STP_OP_CTRL`.
- Callable helpers or declarations: `stp_sync_check`, `stp_island_check`, `stp_queue_work`, `stp_enabled`.
- Direct dependencies pulled into the interface: `<linux/compiler.h>`.

## Control Flow

The file mainly declares call boundaries rather than implementing them. Callers include the header to obtain prototypes or small wrappers, then transfer control into out-of-line s390 subsystem code elsewhere.

## Dependencies

It directly depends on `<linux/compiler.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros.

## Integration Points

The file is an include-time integration point for the s390 architecture port. Generic kernel code or nearby s390 subsystem code includes it to pick up arch-specific contracts without duplicating constants or structure layouts.

## Risks

Packed structs and bitfields make layout drift a primary risk; even small source edits can silently change hardware-visible or ABI-visible offsets.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. Extern declarations imply that link-time failures or missing definitions in the owning subsystem are useful secondary signals. The source itself is 99 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
