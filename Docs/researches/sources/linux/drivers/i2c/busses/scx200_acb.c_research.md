# Research: sources/linux/drivers/i2c/busses/scx200_acb.c

## Purpose
This file implements the National Semiconductor SCx200 ACCESS.bus and AMD CS5535/CS5536 SMBus driver. It exposes SMBus functionality through a polling state machine over legacy I/O port registers.

## Important APIs and Data Structures
`struct scx200_acb_iface` represents one physical bus, including adapter, I/O base, mutex, state-machine fields, result, address byte, command, data pointer, reset flag, and length. `enum scx200_acb_state` enumerates idle, address, command, repeat start, quick, read, and write states. `scx200_acb_algorithm` exposes `.smbus_xfer`.

## Control Flow
Initialization first scans ISA-style fixed base addresses when matching SCx200 PCI bridges are present; if no ISA bus is created, it registers a platform driver for `cs5535-smb`. Creation reserves the I/O region, probes register behavior, resets the controller, and registers the adapter. `scx200_acb_smbus_xfer()` validates SMBus size, prepares state, issues START, sets initial state, polls until idle, resets on error, and converts read words back to CPU endian. `scx200_acb_machine()` advances the state in response to status bits.

## Dependencies
The driver depends on PCI presence checks, platform I/O resources, legacy I/O port access, mutexes, the SMBus subset of the I2C core, and optional module parameters for ISA base addresses.

## Integration Points
It integrates as both ISA scanner and platform driver, with module alias `platform:cs5535-smb`. Adapters are `I2C_CLASS_HWMON` and are either parented to a platform device or tracked in an internal list for ISA-created instances.

## Risks
Polling can time out and mark the interface for reset. Legacy I/O base parameters may conflict with other devices. The driver supports combined SMBus-style transactions but not generic I2C master transfers. ISA-created devices have manual lifetime management through a global list.

## Test and Build Signals
Build requires I2C, PCI, platform, I/O port, and SCx200 headers. Runtime validation should include ISA scan and platform resource paths, SMBus quick/byte/word/I2C-block operations, negative ACK handling, bus error reset, timeout behavior, and module unload cleanup.
