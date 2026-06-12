# Research: sources/linux/drivers/staging/vme_user/vme_tsi148.h

## Purpose
`vme_tsi148.h` is the register and private-structure definition header for the Tundra TSI148 VME bridge driver. It maps the chip's PCI configuration, local control/status, global CSR, CR/CSR, interrupt, DMA, outbound, inbound, RMW, and location-monitor register layout into constants consumed by `vme_tsi148.c`.

## Important APIs/data structures
The header defines PCI vendor/device IDs when absent, resource counts (`TSI148_MAX_MASTER`, `TSI148_MAX_SLAVE`, `TSI148_MAX_DMA`, mailbox/semaphore counts), `struct tsi148_driver`, `struct tsi148_dma_descriptor`, and `struct tsi148_dma_entry`. It contains offset arrays such as `TSI148_LCSR_OT[]`, `TSI148_LCSR_IT[]`, `TSI148_LCSR_DMA[]`, and interrupt bit arrays for IRQ, LM, mailbox, enable, edge/level, status, and clear bits. Bit masks encode transfer protocols, address spaces, data widths, privilege/program/data attributes, interrupt control, DMA source/destination types, status, and CR/CSR controls.

## Control flow
There is no executable control flow beyond static constant arrays. The implementation file uses this header to compute register addresses as base plus per-window/per-channel offset plus field offset, and to translate generic VME attributes into TSI148-specific control words.

## Dependencies
The header assumes kernel types such as `void __iomem`, `wait_queue_head_t`, `dma_addr_t`, `struct mutex`, `struct list_head`, and `__be32`. It is tightly coupled to `vme_tsi148.c` and the generic VME resource structures.

## Integration points
`vme_tsi148.c` is the direct consumer. The constants bridge generic VME flags from `vme.h` to the TSI148 register programming model. DMA descriptor layout is shared with hardware and therefore forms a hardware ABI rather than a software-only struct.

## Risks
Register definitions must exactly match the chip manual; incorrect masks or offsets cause silent hardware misconfiguration. The DMA descriptor must remain 64-bit aligned and big-endian as expected by the ASIC. Static arrays indexed by levels, monitors, channels, or windows require callers to validate indices before use.

## Test/build signals
Build success confirms all constants referenced by `vme_tsi148.c` exist. Runtime evidence comes indirectly from correct TSI148 probe, window programming, interrupt dispatch, LM callbacks, and DMA descriptor execution.
