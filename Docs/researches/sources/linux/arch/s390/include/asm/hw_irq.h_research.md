# Research: sources/linux/arch/s390/include/asm/hw_irq.h

## Purpose
Declares early-init entry points for s390 hardware interrupt subsystems.

## Important APIs/data structures
Exports `init_airq_interrupts()` and `init_cio_interrupts()`. No public structures or macros beyond the include guard are defined.

## Control flow
The file only exposes boot-time setup hooks. One initializes adapter-interrupt handling and the other initializes channel-I/O interrupt handling.

## Dependencies
Includes `linux/msi.h` and `linux/pci.h`, which reflects that adapter interrupts and PCI/MSI are part of the setup story even though the implementations live elsewhere.

## Integration points
Used during arch interrupt bring-up and likely called from early s390 init code before PCI/CIO devices are made operational.

## Risks
The interface is simple, but ordering matters: callers must run these routines at the right stage relative to lowcore setup, ISC registration, and device discovery.

## Test/build signals
Signals come from successful boot on systems using CIO and PCI interrupt paths. Link-time failures or missing init ordering would surface quickly because these are foundational boot hooks.
