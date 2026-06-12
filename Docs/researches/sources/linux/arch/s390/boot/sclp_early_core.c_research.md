# Research: sources/linux/arch/s390/boot/sclp_early_core.c

## Purpose
This file adapts the shared SCLP early-console core to the decompressor environment and supplies a buffer placement guarantee the boot code relies on. It exists so early printk can work before the regular SCLP driver stack is initialized.

## Important APIs/Data Structures
The only local function defined here is sclp_early_setup_buffer, which points the shared SCLP early core at a page-aligned local SCCB buffer. The rest of the implementation is imported from the shared driver source included in this translation unit.

## Control Flow
There is almost no local control flow: sclp_early_setup_buffer hands the address of __sclp_early_sccb to sclp_early_set_buffer. All actual SCLP I/O logic comes from the included shared source.

## Dependencies
It depends on boot.h for declarations and on the imported drivers/s390/char/sclp_early_core.c implementation. The local buffer has to remain page-aligned and below 2 GB, matching the comment and the hardware expectations of early SCLP operations.

## Integration Points
printk.c, startup.c, and memory-discovery code all rely on early SCLP services for messages and hardware queries. This file is the bridge that makes those shared routines usable in the decompressor address space.

## Risks
The main local risk is buffer placement: if the SCCB buffer stops satisfying alignment or addressability constraints, early console and SCLP memory queries can fail in opaque ways. Because most logic is imported, semantics can also change indirectly when the shared driver file changes.

## Test/Build Signals
The practical signal is whether early SCLP reads and console output function during boot. Compile-time validation also covers the included shared implementation in the decompressor-specific configuration context.
