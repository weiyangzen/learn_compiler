# Research: sources/linux/drivers/i2c/busses/i2c-amd756.c

## Purpose
This PCI driver supports SMBus controllers on AMD756/766/768, the first AMD8111 SMBus interface, and NVIDIA nForce. It is a polling SMBus driver using I/O port registers.

## Important APIs/Data Structures
Global `amd756_ioport` stores the single controller base. `amd756_smbus` is the global `i2c_adapter`, and `smbus_algorithm` provides `.smbus_xfer = amd756_access`. `amd756_ids` maps PCI IDs to chip types used for adapter naming and nForce-specific probing.

## Control Flow
`amd756_probe()` rejects duplicate instances, selects the base address differently for nForce and AMD devices, checks ACPI/resource conflicts, requests the region, names the adapter, and registers it. `amd756_access()` programs SMBus address, command, data, and cycle type for quick, byte, byte-data, word-data, or block-data operations. `amd756_transaction()` waits for idle, starts the host cycle, polls completion, decodes protocol, collision, timeout, and success bits, and aborts on stuck busy conditions.

## Dependencies
The driver depends on PCI, ACPI resource checking, I/O port access, sleeps, and the I2C SMBus core. Kconfig requires `PCI && HAS_IOPORT`.

## Integration Points
It is built by `CONFIG_I2C_AMD756` and registers a hardware-monitor class SMBus adapter. The adapter functionality is SMBus-only.

## Risks
Only one instance is supported. Probe uses PCI function-number checks that differ for nForce and AMD devices. Timeout recovery uses host abort and status clearing, which may not fix electrically stuck devices.

## Test/Build Signals
Build with `CONFIG_I2C_AMD756`. Runtime signals include successful adapter registration with chip-specific name, correct handling of AMD and nForce base address paths, SMBus quick/byte/word/block transfers, and error-path coverage for protocol error, collision, timeout, and abort.
