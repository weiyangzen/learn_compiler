# Research: sources/linux/drivers/i3c/master/mipi-i3c-hci/core.c

## Purpose
This is the main MIPI I3C HCI platform driver and I3C master-controller adapter. It discovers HCI register sections, selects command and transport backends, implements I3C master operations, handles top-level interrupts, and coordinates runtime/system power management.

## Important APIs/Data Structures
Key register definitions cover `HC_CONTROL`, capabilities, reset, interrupt status, DAT/DCT sections, PIO, ring headers, and extended capabilities. `struct i3c_hci` comes from `hci.h`. The exported helpers are `i3c_hci_process_xfer()`, `i3c_hci_sync_irq_inactive()`, `mipi_i3c_hci_resume()`, `mipi_i3c_hci_pio_reset()`, `mipi_i3c_hci_dct_index_reset()`, `i3c_hci_rpm_suspend()`, and `i3c_hci_rpm_resume()`.

## Control Flow
Probe maps registers, loads quirk data, initializes hardware, requests IRQs, optionally enables runtime PM, and registers `i3c_hci_ops`. Initialization validates HCI version, reads table offsets/sizes, parses extended capabilities, selects v1 or v2 command hooks, applies quirks, resets the controller, fixes endian mode, and selects DMA before PIO when available. Bus initialization allocates the controller dynamic address, initializes transport state, enables IRQ activity, and enables the bus with Hot-Join disabled. Transfer operations allocate `hci_xfer` arrays, call command hooks, set ROC/TOC/completion, submit via `i3c_hci_process_xfer()`, then decode responses.

## Dependencies
The file depends on Linux platform, PM, IRQ, and I3C master APIs plus `cmd.h`, `dat.h`, `ext_caps.h`, and `hci.h`. AMD quirk helpers are declared in `hci.h` and implemented in `hci_quirks.c`; PIO and DMA backends are exported from their files.

## Integration Points
It is the central integration point for `cmd_v1.c`, `cmd_v2.c`, `dat_v1.c`, `pio.c`, `dma.c`, `ext_caps.c`, and PCI child devices created by `mipi-i3c-hci-pci.c`. It registers OF, ACPI, and platform IDs, including AMD and Intel quirk paths.

## Risks
Power management must preserve DAT and transport state across reset/resume. IBI enable paths assume v1-style DAT-backed per-device data, so v2 behavior requires careful validation. Timeouts call transport dequeue logic, whose semantics differ between PIO and DMA. Shared IRQ handling depends on `irq_inactive` being synchronized during suspend.

## Test/Build Signals
Build signals include successful module compilation with platform, ACPI, and OF match tables. Runtime signals include HCI version notice, DAT/DCT/PIO/RHS offset debug logs, successful DAA and CCC transfers, IRQ dispatch to transport backends, and suspend/resume preserving registered devices.
