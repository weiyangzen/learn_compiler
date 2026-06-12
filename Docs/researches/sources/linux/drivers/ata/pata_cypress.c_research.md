# Research: sources/linux/drivers/ata/pata_cypress.c

## Purpose
`pata_cypress.c` is a small PCI driver for the CY82C693 PATA controller. It only handles the primary ATA function, programs straightforward PIO timings, and optionally enables bus-master DMA through a module parameter.

## Important APIs and data structures
- The register enum defines both PCI config-space timing bytes and the low I/O “magic” index/data ports used for DMA timing.
- `enable_dma` is a module parameter that decides whether `mwdma_mask` is exposed at probe time.
- `cy82c693_set_piomode()` computes ATA timing and writes per-device setup, 16-bit, and 8-bit timing values into PCI config space.
- `cy82c693_set_dmamode()` uses indexed low-I/O writes to set the DMA mode and a timeout register.
- `cy82c693_init_one()` restricts attachment to `PCI_FUNC(devfn) == 1`, exposing only the primary port and masking out the secondary.

## Control flow
1. Probe checks that the matched function is the primary ATA function; other functions are rejected with `-ENODEV`.
2. Depending on `enable_dma`, probe optionally exposes MWDMA2 support in the shared static `ata_port_info`.
3. The host is registered through `ata_pci_bmdma_init_one()` with a dummy secondary port.
4. Runtime PIO or DMA mode requests directly program controller registers without additional reset or filtering logic.
5. Suspend/resume use generic ATA PCI helpers.

## Dependencies
The driver depends on PCI config-space access, raw port I/O through `outb()`, libata BMDMA helpers, and ATA timing computation.

## Integration points
Integration is minimal: one PCI ID, one active port, and generic libata BMDMA support. The only policy input from userspace is the `enable_dma` module parameter.

## Risks
The hardware relies on undocumented low I/O “magic” registers for DMA timing, so portability and maintainability are limited. The source also explicitly ignores the secondary channel, leaving a FIXME. Because `info` is a static mutable struct, future concurrent probe assumptions would need scrutiny.

## Test/build signals
Build signals are simple: one PCI driver, one module parameter, and generic PM hooks. No tests are present. Validation should confirm primary-only attach, DMA enable/disable behavior, and correct indexed DMA programming on systems that still use this chip.
