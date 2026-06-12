# Research: sources/linux/drivers/media/rc/fintek-cir.h

## Purpose
This header defines the Fintek CIR driver state, debug helpers, packet constants, SuperIO configuration registers, CIR register offsets, and interrupt/status bit masks used by `fintek-cir.c`.

## Important APIs/Data Structures
`struct fintek_dev` stores PNP and rc-core objects, RX/TX buffers, config port pair, CIR I/O/IRQ resources, chip identity, feature flags, RX mode flags, parser state, and carrier settings. Constants describe command packet layout, sample encoding, command IDs, RX/TX buffer lengths, global control registers, logical-device IDs, CIR config registers, ACPI wake bits, and CIR status/TX control flags.

## Control Flow
The header has no executable control flow. Its parser-state enum defines how `fintek_process_rx_ir_data` advances through command headers, subcommands, command data, and raw IR sample data.

## Dependencies
It depends on spinlocks and ioctl-related kernel headers, with implementation-side dependencies on PNP, I/O, IRQ, and rc-core.

## Integration Points
The constants connect the driver to Fintek SuperIO hardware and to rc-core's raw IR sample expectations. The wake register constants integrate CIR wake with the ACPI logical device.

## Risks
Because SuperIO register programming is low-level, wrong constants can affect unrelated logical devices or disable CIR hardware. Parser constants are shared with mceusb-like packet semantics and must stay aligned with hardware output.

## Test/Build Signals
The header is validated by compiling `fintek-cir.c`. Runtime validation is indirect through correct chip detection, CIR register initialization, IRQ logging, and raw event decoding.
