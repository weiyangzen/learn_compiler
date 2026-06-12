# Research: sources/linux/drivers/mmc/host/dw_mmc-pci.c

## Purpose

Provides PCI bus glue for a Synopsys DesignWare MMC controller. It allocates a DW MMC host for a PCI function, maps BAR resources, supplies fixed platform parameters, and delegates controller operation to the common `dw_mmc.c` core.

## Important APIs and Data Structures

- `DW_MCI_CAPABILITIES` declares 4-bit/8-bit data, MMC high-speed, SD high-speed, and SDIO IRQ support.
- `pci_drv_data` passes those common capabilities through `struct dw_mci_drv_data`.
- `dw_mci_pci_probe()` enables the PCI device, allocates `struct dw_mci`, initializes IRQ/fifo/detect-delay/bus-clock fields, maps `BAR_2`, enables bus mastering, and calls `dw_mci_probe()`.
- `dw_mci_pci_remove()` calls `dw_mci_remove()`.
- `dw_mci_pci_id[]` binds vendor/device IDs `0x700:0x1107`.

## Control Flow

PCI probe uses managed PCI helpers, initializes the common DW host structure, maps the controller registers from BAR 2, and lets the common DW MMC probe initialize clocks, DMA/PIO, interrupts, and MMC host registration. Remove fetches the stored host and delegates cleanup to the common core.

## Dependencies

The file depends on PCI core APIs, managed PCI I/O mapping, IRQ sharing, MMC host types, runtime PM ops exported by the DW MMC platform/common layer, and `dw_mmc.h`.

## Integration Points

This file integrates the DW MMC core with PCI enumeration rather than device tree/platform resources. It sets `host->irq_flags = IRQF_SHARED`, `fifo_depth = 32`, `detect_delay_ms = 200`, and `bus_hz = 33 MHz` before calling `dw_mci_probe()`.

## Risks

The BAR index and fixed bus parameters must match the PCI IP wrapper. Runtime PM uses `dw_mci_pmops`, so PCI-specific power behavior is minimal. Shared IRQ operation depends on the common interrupt handler safely ignoring unrelated interrupts.

## Test and Build Signals

Build with PCI and DW MMC support. Runtime signals include successful BAR 2 mapping, PCI bus mastering enabled, common DW probe logs, and clean removal through `dw_mci_remove()`.
