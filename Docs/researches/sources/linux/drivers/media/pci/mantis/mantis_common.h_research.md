# Research: sources/linux/drivers/media/pci/mantis/mantis_common.h

## Purpose
`mantis_common.h` defines the shared state, configuration, logging, and MMIO helpers used across the Mantis PCI bridge driver.

## Important APIs/Data Structures
The main structures are `struct mantis_hwconfig`, `struct mantis_pci_drvdata`, and `struct mantis_pci`. `mantis_hwconfig` describes board model/type, transport stream size, UART framing, frontend init callback, GPIO power/reset pins, and I2C mode. `mantis_pci` aggregates PCI/MMIO state, DMA buffers, I2C adapter, DVB objects, interrupt masks, GPIO/HIF state, CA state, UART work, and RC input metadata.

## Control Flow
This header is not executable driver flow, but its inline helpers `mantis_mask_ints` and `mantis_unmask_ints` serialize interrupt-mask updates with `intmask_lock` and write `MANTIS_INT_MASK` through `mmread/mmwrite`.

## Dependencies
It depends on Linux interrupt, mutex, and workqueue APIs, plus local `mantis_reg.h`, `mantis_uart.h`, and `mantis_link.h`. Consumers also rely on DVB, PCI, I2C, and RC definitions included elsewhere.

## Integration Points
Every Mantis subsystem shares `struct mantis_pci`; this header is the contract connecting PCI probe, DMA, DVB, I2C, UART, HIF/CA, input, and board frontend files.

## Risks
The `dprintk` macro assumes an in-scope variable named `mantis`, which is fragile and can obscure compile errors. Interrupt mask helpers use MMIO macros tied to that same local name.

## Test/Build Signals
Compile-time validation comes from all Mantis objects including this header. Runtime signals include correct interrupt masking/unmasking and consistent board config data during probe and teardown.
