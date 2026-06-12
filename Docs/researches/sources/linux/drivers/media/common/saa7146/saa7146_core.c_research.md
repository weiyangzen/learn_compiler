# Research: sources/linux/drivers/media/common/saa7146/saa7146_core.c

## Purpose
This file implements the generic SAA7146 PCI core: device probe/remove, extension registration, interrupt dispatch, GPIO control, DEBI wait helpers, and DMA page-table allocation/build utilities.

## Important APIs/Data Structures
- `saa7146_register_extension()` and `saa7146_unregister_extension()` wrap `pci_register_driver()` for board extensions.
- `saa7146_init_one()` and `saa7146_remove_one()` are the PCI probe/remove callbacks.
- `interrupt_hw()` dispatches extension, video/VBI, and I2C interrupts.
- `saa7146_pgtable_alloc/free/build_single()` and `saa7146_vmalloc_build_pgtable()` manage hardware page tables.
- `saa7146_setgpio()` updates per-port GPIO control bits.
- `saa7146_wait_for_debi_done()` waits for DEBI register programming and transfer completion.

## Control Flow
Probe allocates `struct saa7146_dev`, enables PCI, requests BAR0, maps registers, disables interrupts/DMA, requests IRQ, allocates coherent RPS/I2C command buffers, initializes locks and wait queues, sets PCI arbitration, then calls extension `probe` and `attach`. Interrupt handling reads ISR, lets extension-specific handlers consume their mask, routes RPS0/RPS1 to `vv_callback`, wakes pending I2C transfers, disables unhandled sources, and acknowledges the original ISR. Remove calls extension detach, disables DMA/IRQs, frees coherent buffers, unmaps PCI memory, releases PCI state, and frees the device.

## Dependencies
- Linux PCI, IRQ, DMA mapping, scatterlist, vmalloc, locks, and wait queues.
- SAA7146 register and macro definitions from `<media/drv-intf/saa7146.h>`.
- Extension callbacks supplied through `struct saa7146_extension`.

## Integration Points
Board-specific SAA7146 drivers register extensions that provide PCI IDs, attach/detach callbacks, optional IRQ handling, and optional video/VBI setup. The VV module consumes exported page-table, GPIO, I2C, and debug symbols.

## Risks
- Probe unwind is multi-stage; each allocation has a matching label and order matters.
- Interrupt code disables unhandled sources, so incorrect masks can silence hardware events.
- Page-table code fills unused entries with the last valid page; callers must provide nonempty SG lists.
- DEBI waits have separate sleep and busy-loop paths with fixed timeouts.

## Test/Build Signals
- Build signal: exported GPL symbols must resolve for extension and VV modules.
- Runtime signal: PCI probe should log found memory, revision, IRQ, and subsystem IDs.
- Interrupt signal: I2C waiters should wake only when a transfer is pending; unexpected I2C IRQs produce warnings.
