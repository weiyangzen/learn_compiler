# Research: sources/linux/drivers/hid/intel-thc-hid/intel-quickspi/quickspi-dev.h

## Purpose
Defines QuickSPI PCI IDs, ACPI DSM constants, SPI protocol configuration bitfields/defaults, device states, platform data, and the main QuickSPI device structure.

## Important APIs/data structures
Defines PCI IDs for MTL/LNL/PTL/WCL/ARL/NVL SPI ports, HIDSPI/QuickSPI/platform ACPI function numbers, IO-mode and performance bitfields, packet-size defaults, runtime PM delay, `enum quickspi_dev_state`, `struct quickspi_driver_data`, and `struct quickspi_device`. The device structure stores THC/HID/ACPI pointers, descriptor, SPI register addresses/opcodes/modes/frequency/packet limits, LTR values, report buffers/length, and wait queues/completion flags.

## Control flow
State values cover initiated, resetting, reset, enabled, and disabled phases. Wait queues coordinate synchronous reset, non-DMA interrupts, descriptor retrieval, GET report, and SET report operations with the IRQ handler.

## Dependencies
Includes Linux bit macros, HID-over-SPI, sizes, wait queues, and `quickspi-protocol.h`.

## Integration points
Shared by QuickSPI PCI, HID, and protocol files. ACPI-populated fields drive THC SPI read/write configuration and protocol transactions.

## Risks
State/completion flags are simple booleans touched in interrupt and process contexts. `report_len` is reused both as buffer length state and response length. Device configuration relies heavily on ACPI values matching hardware expectations.

## Test/build signals
Build validates HIDSPI definitions and local prototypes. Runtime validation includes ACPI parsing, THC SPI configuration, reset completion, descriptor/report flows, and HID input delivery.
