# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-devtrace-io.h

## Purpose
This trace header defines iwlwifi IO tracepoints for CSR/MMIO reads and writes, peripheral register access, interrupt entry, MSI-X interrupt causes, and ICT table reads.

## Important APIs/Data Structures
Tracepoints include `iwlwifi_dev_ioread32`, `iwlwifi_dev_iowrite8`, `iwlwifi_dev_iowrite32`, `iwlwifi_dev_iowrite64`, `iwlwifi_dev_iowrite_prph32`, `iwlwifi_dev_iowrite_prph64`, `iwlwifi_dev_ioread_prph32`, `iwlwifi_dev_irq`, `iwlwifi_dev_irq_msix`, and `iwlwifi_dev_ict_read`. Each records device name plus offsets, values, MSI-X entry, default-IRQ flag, or interrupt cause registers.

## Control Flow
There is no driver logic beyond tracepoint field assignment. Transport IO paths call these tracepoints around register access and interrupt processing. The trace events format stored fields through `TP_printk`.

## Dependencies
It depends on Linux tracepoint and PCI/MSI-X definitions and on `DEV_ENTRY`/`DEV_ASSIGN` macros from `iwl-devtrace.h`.

## Integration Points
Included by `iwl-devtrace.h` and instantiated by `iwl-devtrace.c`, these tracepoints provide observability for PCIe transport register traffic and interrupt cause decoding.

## Risks
High-frequency IO tracing can be expensive and produce large traces. Offset/value formatting must match field widths, especially for 64-bit writes. Interrupt tracepoints intentionally record raw cause values, so later analysis must know the CSR/MSI-X bit layout from `iwl-csr.h`.

## Test/Build Signals
Build with device tracing enabled. Runtime validation should enable each IO tracepoint, exercise MMIO and PRPH reads/writes, trigger legacy and MSI-X interrupts, and confirm ICT reads appear with expected indexes and values.
