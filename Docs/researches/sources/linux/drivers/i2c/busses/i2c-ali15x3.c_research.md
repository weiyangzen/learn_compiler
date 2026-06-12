# Research: sources/linux/drivers/i2c/busses/i2c-ali15x3.c

## Purpose
This PCI driver supports ALi M1514/M1543-family SMBus host controllers. It manages the SMB host side only and does not use interrupts.

## Important APIs/Data Structures
`force_addr` is a module parameter for forcing the SMBus I/O base. `ali15x3_smba` stores the single global base. `ali15x3_adapter` and `smbus_algorithm` register SMBus-only transfers through `ali15x3_access()` and `ali15x3_func()`.

## Control Flow
`ali15x3_setup()` unlocks address registers, reads or forces the base address, checks ACPI/resource conflicts, enables the SMBus device/controller if necessary, and programs the SMB clock. `ali15x3_access()` clears status, waits for idle, writes registers for quick, byte, byte-data, word-data, or block-data transfers, then calls `ali15x3_transaction()`. The transaction function handles busy reset, starts the command, polls for done/error, and reports device, collision, terminated, or timeout conditions.

## Dependencies
The file depends on PCI config access, ACPI region checks, I/O port access, delays, module parameters, and I2C SMBus APIs. Kconfig requires `PCI && HAS_IOPORT`.

## Integration Points
The driver is selected by `CONFIG_I2C_ALI15X3`, creates one hardware-monitor class adapter, and shares the generic I2C SMBus algorithm interface with legacy monitoring clients.

## Risks
Forcing an address can conflict with firmware or other devices if used incorrectly. The hardware maps collision and no-response into one status bit. Global state limits the driver to one instance. Busy reset may not recover electrically stuck buses.

## Test/Build Signals
Build with `CONFIG_I2C_ALI15X3`. Runtime checks should cover normal BIOS-provided base, `force_addr`, quick/byte/word/block transactions, adapter removal, and error paths for idle timeout, collision/no-response, device error, and terminated transactions.
