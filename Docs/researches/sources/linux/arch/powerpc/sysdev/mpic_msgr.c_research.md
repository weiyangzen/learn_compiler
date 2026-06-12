# Research: sources/linux/arch/powerpc/sysdev/mpic_msgr.c

## Purpose
Implements management of MPIC message registers described by firmware, exposing a small allocation/enable/disable API for clients that need message-register blocks on Freescale MPIC hardware.

## Important APIs/Data Structures
The exported APIs are `mpic_msgr_get()`, `mpic_msgr_put()`, `mpic_msgr_enable()`, and `mpic_msgr_disable()`. Core state includes the global array `mpic_msgrs`, the register count, the raw spinlock protecting allocation, and the per-register `struct mpic_msgr` objects populated during probe.

## Control Flow
Initialization happens through the `platform_driver` registered at `subsys_initcall`. `mpic_msgr_probe()` lazily allocates the global register array, maps one message-register block, resolves its alias-based block number, reads the receive mask, instantiates four `struct mpic_msgr` descriptors, assigns optional receive IRQs, disables each register, and stores the objects in the global array. At runtime `mpic_msgr_get()` reserves a register if marked free, while the enable/disable/put helpers manipulate the MER bits under spinlocks.

## Dependencies
Depends on OF node/property helpers, platform-driver probing, `asm/mpic_msgr.h` for the register object definition, MMIO accessors, and the `aliases` device-tree node for block ordering.

## Integration Points
Client code can request numbered message registers through the exported API after the platform driver has probed all `fsl,mpic-v3.1-msgr` blocks. Probe ordering and alias naming determine the stable logical numbering.

## Risks
The block-numbering logic depends on DT aliases and is explicitly inefficient but accepted because probe count is low. `mpic_msgr_get()` returns `-EBUSY` semantics via an error pointer default but does not clearly distinguish the "already in use" case after lock acquisition if the state changed. Partial-probe failures can also leave global state only partially populated.

## Test/Build Signals
There are no self-tests. Runtime logs about discovered message registers, initialized blocks, and assigned IRQs are the main bring-up signals.
