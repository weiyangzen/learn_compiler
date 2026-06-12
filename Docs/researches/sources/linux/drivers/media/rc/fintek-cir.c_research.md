# Research: sources/linux/drivers/media/rc/fintek-cir.c

## Purpose
This PNP driver supports Fintek LPC SuperIO consumer IR receivers/transceivers. In this version it primarily registers a raw IR receiver with rc-core, configures SuperIO logical devices, handles interrupts, and enables wake.

## Important APIs/Data Structures
`struct fintek_dev` from `fintek-cir.h` holds PNP/rc-core state, config index/data ports, CIR I/O/IRQ resources, chip identity, parser state, and RX buffering. Helpers manage SuperIO config mode, logical-device selection, CIR register reads/writes, hardware detection, logical-device initialization, wake enable, RX packet parsing, and ISR handling.

## Control Flow
Probe allocates state, validates PNP port/IRQ resources, selects config ports, detects chip/vendor/logical-device revision, initializes the CIR logical device with I/O address and IRQ, initializes CIR registers, fills an rc-core raw device, requests I/O/IRQ resources, registers the rc device, and enables wake capability. Open enables the CIR logical device and interrupts; close disables it. ISR selects the logical device, reads status, drains RX data while receive/timeout flags remain active, parses command/data packets into raw IR events, acknowledges status bits, and returns handled status. Remove unregisters rc-core, disables CIR, enables wake, and frees resources.

## Dependencies
It depends on PNP, I/O port operations, IRQs, spinlocks, rc-core raw IR APIs, and the Fintek register definitions in `fintek-cir.h`.

## Integration Points
The driver integrates SuperIO configuration registers with rc-core raw decoding and system wake configuration through ACPI logical-device registers.

## Risks
SuperIO config-port selection and logical-device number differ by revision. RX parsing is stateful and can be disrupted by unexpected command headers or buffer overflow. Transmit-related fields exist in the state/header but this file does not fully expose TX callbacks.

## Test/Build Signals
Build requires `CONFIG_IR_FINTEK`. Runtime signals include PNP ID `FIT0002`, successful vendor/chip reads, I/O/IRQ claim, rc device registration, raw IR events, and wake behavior across suspend/shutdown.
