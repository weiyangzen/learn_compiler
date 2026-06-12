# Research: sources/linux/drivers/gpib/pc2/pc2_gpib.c

## Purpose
This file implements GPIB support for PCII, PCIIa, PCIIa CB7210, and PCII/IIa-compatible boards. It is mostly an adapter layer from `struct gpib_interface` callbacks to the shared NEC7210 library, with board-specific ISA I/O region mapping, interrupt clearing, register spacing, and attach/detach handling.

## Important APIs/data structures
- `struct pc2_priv` wraps `struct nec7210_priv`, the configured IRQ, and an optional PCIIa interrupt-clear I/O address.
- `pc2_interrupt()` delegates to `nec7210_interrupt()`.
- `pc2a_interrupt()` reads ISR1/ISR2, clears the external latch at `0x2f0 + irq`, and calls `nec7210_interrupt_have_status()`.
- Wrapper callbacks forward read, write, command, bus control, EOS, status, address, and poll operations to NEC7210 helpers.
- Attach variants select chipset/register layout: `pc2_attach()`, `pc2a_attach()`, `pc2a_cb7210_attach()`, and `pc2_2a_attach()`.
- Four `gpib_interface` instances expose `pcII`, `pcIIa`, `pcIIa_cb7210`, and `pcII_IIa`.

## Control flow
Module initialization registers the four GPIB interfaces and unwinds previous registrations on failure. Attach allocates private state, initializes NEC7210 I/O-port callbacks, optionally notes unsupported DMA unless `PC2_DMA` is compiled, reserves I/O regions, resets the board, requests IRQs, requests a pseudo IRQ for ATN polling, programs the internal counter for an 8 MHz clock, and brings the NEC7210 board online.

PCII uses one contiguous I/O region of size 8 with register offset 1. PCIIa-style boards validate base addresses against `0x[0246]2e1`, use register offset `0x400`, reserve each register as a separate one-byte region, optionally reserve the interrupt-clear port, and clear the latch before reset/online. Detach reverses pseudo IRQ, IRQ, region, clear-register, DMA buffer/channel, and private allocation state.

## Dependencies
- `nec7210.h` provides controller operations, register constants, chip types, and I/O accessors.
- `gpibP.h` supplies board/config structures, driver registration, pseudo IRQ helpers, status bits, locks, and wait/event infrastructure.
- ISA/port APIs include `request_region()`, `release_region()`, `request_irq()`, `free_irq()`, `outb()`, optional ISA DMA APIs, and coherent DMA allocation.

## Integration points
- Registered `gpib_interface` names are selected by user configuration.
- `board->private_data` embeds `nec7210_priv` expected by the shared library.
- `gpib_request_pseudo_irq()` integrates polling with the GPIB core for ATN detection.
- The Makefile builds this file when `CONFIG_GPIB_PC2` is set.

## Risks
- Several attach error paths return after allocating private data, reserving regions, requesting IRQs, or allocating DMA without central cleanup.
- DMA support is effectively disabled unless `PC2_DMA` is defined, and comments note the driver lacks `isa_register_driver()` integration needed for `struct device` handling.
- PCIIa base and IRQ constraints are strict and sometimes return `-1` rather than standard errno.
- `line_status` is `NULL` for all exported interfaces, so bus-line status queries are unsupported.

## Test/build signals
- Built by `obj-$(CONFIG_GPIB_PC2) += pc2_gpib.o`.
- Compile coverage requires I/O-port-capable kernel support and NEC7210/GPIB headers.
- Runtime validation should cover attach/detach for each interface name, invalid PCIIa base/IRQ rejection, pseudo IRQ allocation failure, IRQ handling with external clear, and read/write/command delegation.
