# Research: sources/linux/drivers/dma/dw/pci.c

## Purpose
- Implements the PCI transport driver for DesignWare DMAC and Intel-derived iDMA32 devices.
- Maps PCI resources, selects the correct backend descriptor from the PCI ID table, and hands a populated `dw_dma_chip` to the shared core.

## Important APIs/Data Structures
- `dw_pci_probe()` performs PCI enablement, BAR mapping, DMA mask setup, backend descriptor duplication, chip allocation, and backend probe dispatch.
- `dw_pci_remove()` unwinds ACPI controller registration and delegates teardown to the selected backend remove callback.
- PM hooks `dw_pci_suspend_late()` and `dw_pci_resume_early()` call the shared enable/disable helpers around system sleep.
- The PCI ID table maps Intel device IDs to `dw_dma_chip_pdata`, `idma32_chip_pdata`, or `xbar_chip_pdata`.

## Control Flow
- Probe enables the PCI device, maps BAR0, sets bus-mastering and MWI, enforces a 32-bit coherent DMA mask, duplicates the matched backend policy object, and fills a `dw_dma_chip`.
- The backend-specific `probe` callback then allocates the actual controller object and registers the DMA Engine device through the common core.
- On success, driver data is stored and ACPI DMA controller registration is attempted.
- Remove frees the ACPI mapping first, then delegates device teardown to the chosen backend remove callback.

## Dependencies
- Depends on PCI core APIs, the shared DW DMAC core/helpers, and optional ACPI DMA controller support.
- Relies on `internal.h` backend descriptors to specialize generic versus iDMA32 behavior.

## Integration Points
- Connects PCI-enumerated DW DMAC hardware to the common runtime implementation.
- The same wrapper supports multiple Intel SoC generations by selecting different backend policy descriptors from the PCI ID table.

## Risks
- Backend policy objects are duplicated into mutable driver data; transport code and ACPI helpers both rely on that state remaining intact.
- The wrapper assumes BAR0 contains the register window for every supported device ID; new hardware with different mapping would require explicit changes.
- Suspend/resume only toggles the shared DMA enable helpers, so deeper variant-specific PM needs must still be reflected in the common core/backend logic.

## Test/Build Signals
- Build success under `CONFIG_PCI` and the relevant backend symbols is the main signal.
- Runtime validation includes clean probe/remove on the listed Intel PCI IDs and successful ACPI DMA translation on ACPI-enumerated systems.
