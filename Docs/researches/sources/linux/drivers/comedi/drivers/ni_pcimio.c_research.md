# Research: sources/linux/drivers/comedi/drivers/ni_pcimio.c

## Purpose

`ni_pcimio.c` is the PCI/PXI/PCIe wrapper for a large family of NI MIO E-series, M-series, 67xx, 611x, and 6143 boards. It supplies the PCI-facing board catalog, attaches MITE DMA resources, handles family-specific early initialization, and then delegates most functional device behavior to the shared `ni_mio_common.c` implementation.

## Important APIs and data structures

- `ni_boards[]` is the central board descriptor table. Entries encode analog and digital capabilities, FIFO sizes, register family, calibration hardware, route aliases, and output range tables for dozens of supported boards.
- The file defines additional analog-output range tables such as `range_ni_E_ao_ext`, `range_ni_M_628x_ao`, and `range_ni_M_625x_ao`, which are referenced by board descriptors.
- `pcimio_auto_attach()` is the main constructor. It enables PCI resources, allocates `ni_private`, attaches the MITE bridge, sets family flags in `devpriv`, allocates the AI/AO/CDO/GPCT DMA rings, performs any early family-specific initialization, requests the IRQ, and calls `ni_E_init()`.
- `m_series_init_eeprom_buffer()` temporarily remaps a MITE I/O window to copy calibration EEPROM bytes into `devpriv->eeprom_buffer`.
- `init_6143()` programs PCI-6143-specific registers before the common initializer runs.
- `pcimio_detach()` performs the bus-side cleanup: free IRQ, free all DMA rings, detach MITE, unmap MMIO, and disable PCI.

## Control flow

The PCI driver probes through `ni_pcimio_pci_probe()`, which hands off to `comedi_pci_auto_config()` and then `pcimio_auto_attach()`. Attach resolves the board by PCI table index, enables the PCI function, allocates shared private state, attaches the MITE bridge, and derives feature flags from `board->reg_type`. It then allocates separate MITE rings for analog input, analog output, correlated digital output, and both counters.

Before common initialization, the wrapper performs selective pre-work: M-series boards get EEPROM buffering, and PCI-6143 boards receive custom STC/FIFO programming. If the PCI function exposes an IRQ, the wrapper registers `ni_E_interrupt`. It then calls `ni_E_init(dev, 0, 1)`, which builds the subdevice graph and runtime handlers. After success, the wrapper installs `buf_change` callbacks on the AI, AO, DIO, and GPCT subdevices so buffer reconfiguration flows down into MITE ring updates.

Detachment mirrors the wrapper-owned resources rather than the subdevice layer: common GPCT teardown is delegated to `mio_common_detach()`, while this file handles PCI and DMA resource lifetime explicitly.

## Dependencies

- Linux PCI infrastructure, delays, MMIO helpers, and endian support.
- Comedi PCI glue for auto-config, PCI enable/disable, and subdevice exposure.
- `mite.h` for bridge attachment and multiple DMA ring allocations.
- `ni_stc.h` and the included `ni_mio_common.c` for the bulk of subdevice logic, interrupt handling, routing, and register-level operation.
- The file relies on `ni_E_interrupt`, `ni_alloc_private`, `ni_E_init`, and `mio_common_detach` supplied by the included common implementation.

## Integration points

- This wrapper is the main MMIO/DMA-enabled integration target for `ni_mio_common.c`; it defines `PCIDMA`, which changes how the shared file performs register access and enables additional DMA-backed paths.
- The board table and PCI ID table determine how a broad range of NI products collapse onto one shared Comedi driver implementation.
- `buf_change` callbacks installed after `ni_E_init()` connect Comedi buffer resizing to the corresponding MITE ring update functions in the common code.
- Route naming and higher-level signal routing features are inherited from `ni_mio_common.c` once the common initializer assigns device-family routing tables.

## Risks

- The file supports many hardware families in one wrapper, so errors in `reg_type` classification or board metadata can misconfigure large portions of the shared runtime path.
- Resource setup order is deep: PCI enablement, private allocation, MITE attach, five DMA ring allocations, optional pre-init, optional IRQ registration, then common initialization. Any partial failure relies on detach-time symmetry across several resource classes.
- M-series EEPROM access temporarily reprograms MITE window registers. That is necessary but invasive and therefore sensitive to sequencing mistakes.
- The wrapper assumes IRQ registration can happen before `ni_E_init()` finalizes subdevices; spurious interrupts are handled by the common code’s `dev->attached` guard, but this remains a lifecycle-sensitive pattern.
- Local comments document known feature caveats such as uncertain board metadata, incomplete SCXI support on M-series, and DMA-trigger limitations for AI.

## Test/build signals

- The file is a full module translation unit and registers through `module_comedi_pci_driver(ni_pcimio_driver, ni_pcimio_pci_driver)`.
- `#define PCIDMA` is a major build-time signal: it changes the included common file into MMIO/DMA mode instead of PIO mode.
- The large PCI ID table is the strongest local signal of expected hardware coverage and should guide attachment testing across board families.
- The header comments include explicit behavioral caveats for DMA-trigger handling, digital I/O on 673x, PCI-6143 semantics, and potentially incorrect board metadata, all of which are useful validation targets.
