# Research: sources/linux/drivers/rapidio/devices/Kconfig

## Purpose
This Kconfig fragment defines RapidIO master-port device options. In this subset it exposes the IDT Tsi721 PCI Express to Serial RapidIO controller driver.

## Important APIs and Data Structures
- `RAPIDIO_TSI721` is a tristate option named "IDT Tsi721 PCI Express SRIO Controller support".
- It depends on `RAPIDIO && PCIEPORTBUS`.
- Its default is `n`.
- The help text describes support for the IDT Tsi721 PCI Express Serial RapidIO controller.

## Control Flow
The parent RapidIO Kconfig sources this file inside the RapidIO menu. When `RAPIDIO_TSI721` is selected as built-in or module, the devices Makefile builds the Tsi721 mport driver objects.

## Dependencies
The option requires the RapidIO core and PCIe port bus support. At source level, the selected driver also relies on PCI, DMA mapping, interrupt, MSI/MSI-X when enabled, and RapidIO mport APIs, but those are not expressed directly in this short Kconfig fragment.

## Integration Points
`RAPIDIO_TSI721` controls `tsi721_mport.o` in `drivers/rapidio/devices/Makefile`. The built driver registers as a PCI driver for the Tsi721 device ID and then registers a RapidIO mport with the core. If `RAPIDIO_DMA_ENGINE` is also enabled, the same object gains `tsi721_dma.o`.

## Risks
- The dependency is minimal; unsupported architectures could still expose the option if they provide PCIe port bus and RapidIO core.
- The default `n` means users need to opt in explicitly even when RapidIO is enabled.
- DMAEngine functionality is not selected here; it depends on the parent `RAPIDIO_DMA_ENGINE` symbol.

## Test and Build Signals
Configuration tests should verify that the option is hidden unless both `RAPIDIO` and `PCIEPORTBUS` are enabled. Build tests should confirm `RAPIDIO_TSI721=m` produces the Tsi721 mport module, and that enabling `RAPIDIO_DMA_ENGINE` adds the DMA support object through the devices Makefile.
