# Research: sources/linux/drivers/i2c/busses/i2c-piix4.c

## Purpose

This file implements the PCI SMBus driver for Intel PIIX4-compatible host controllers and many ServerWorks, ATI, AMD, and Hygon derivatives. It exposes one or more Linux I2C adapters backed by SMBus I/O ports, including multi-port SB800/Hudson/KernCZ controllers and auxiliary SMBus interfaces.

## Important APIs and Data Structures

`struct i2c_piix4_adapdata` stores the SMBus base address, SB800 port metadata, IMC-notification state, and MMIO-vs-port selector configuration. The main algorithms are `smbus_algorithm` for classic controllers and `piix4_smbus_algorithm_sb800` for SB800 multi-port controllers. `piix4_access()` implements SMBus quick, byte, byte-data, word-data, and block-data transactions; `piix4_transaction()` performs the common host-start, wait, status decode, and cleanup sequence.

The file also exports `piix4_transaction()`, `piix4_sb800_region_request()`, `piix4_sb800_region_release()`, and `piix4_sb800_port_sel()` in the `PIIX4_SMBUS` namespace for related code. Static globals track SB800 port-selection registers and the currently registered main and auxiliary adapters.

## Control Flow

Probe first identifies whether the PCI device is an SB800-family controller. Classic setup reads the SMBus base address from PCI config or dangerous force parameters, checks DMI blacklists, verifies ACPI/I/O region ownership, optionally enables the host controller, and returns the base address. SB800 setup reads enable and base registers through either index I/O ports or FCH MMIO, requests the SMBus I/O region, discovers the port-selection register, and handles auxiliary buses separately.

Adapter creation allocates an `i2c_adapter` plus adapter data, selects the algorithm, sets ACPI companions when present, registers the adapter, and enables SPD write-protect support for the main port. SB800 main setup registers multiple logical adapters over the same SMBus base and switches ports around each transfer.

For a transfer, `piix4_access()` programs address, command, data, and transaction type registers, calls `piix4_transaction()`, and copies read data back. `piix4_access_sb800()` first requests the SB800 selector region, grabs the SMBus semaphore, optionally asks the IMC to sleep for block transactions, switches the active port, delegates to `piix4_access()`, restores the previous port, releases the semaphore, wakes the IMC, and releases the selector region.

## Dependencies

The driver depends on PCI, DMI, ACPI region checks, x86 AMD FCH platform data definitions, raw I/O port access, optional MMIO for newer AMD revisions, the Linux I2C/SMBus core, and `i2c-piix4.h`. It uses `i2c-smbus` SPD helper support for DIMM EEPROM write-enable integration.

## Integration Points

The PCI ID table binds supported southbridge SMBus functions. Module parameters `force` and `force_addr` allow dangerous manual enablement for legacy hardware. ACPI companions are propagated to adapters by hardware port number. Exported SB800 helpers are integration points for other AMD FCH SMBus code using the same selector/register locking.

## Risks

The driver touches low-level chipset registers and has explicit unsafe-system DMI refusals. Force parameters can enable or move SMBus hardware behind firmware's back. SB800 port switching must restore the previous port or firmware/IMC users may observe the wrong bus. Block transfers can collide with the IMC if notification fails. Global adapter arrays and port-selection globals assume one PIIX4-family PCI device.

## Test and Build Signals

Build signals include PCI, ACPI, DMI, I/O port, and `i2c-piix4.h` symbol consistency, plus namespace exports for SB800 helpers. Runtime tests should cover adapter registration for classic, SB800 multi-port, and auxiliary buses; SMBus quick/byte/word/block transactions; timeout and NACK status paths; DMI blacklist refusal; ACPI region conflicts; and cleanup after partial adapter-registration failure.
