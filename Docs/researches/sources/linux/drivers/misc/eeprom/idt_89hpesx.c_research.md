# Research: sources/linux/drivers/misc/eeprom/idt_89hpesx.c

## Purpose

This file implements an I2C/SMBus driver for the IDT 89HPESx PCIe switch SMBus-slave interface. Its primary purpose is to expose the switch-attached private EEPROM as a binary sysfs file, with an additional debugfs interface for reading and writing switch CSRs.

## Important APIs/Data Structures

- `struct idt_89hpesx_dev` stores EEPROM size/read-only/address information, initial command bytes, selected SMBus read/write function pointers, a mutex, current CSR address, the I2C client, and created sysfs/debugfs state.
- `struct idt_smb_seq` is the generic SMBus transaction wrapper: command code, byte count, and data buffer.
- `struct idt_eeprom_seq` is the packed EEPROM command payload with command, EEPROM address, memory address, and one data byte.
- `struct idt_csr_seq` is the packed CSR command payload with command, CSR address, and 32-bit data.
- SMBus transport implementations include byte, word, SMBus block, and I2C-block variants for both read and write.
- EEPROM sysfs is provided by `BIN_ATTR_RW(eeprom, EEPROM_DEF_SIZE)`, copied and resized at probe.
- CSR debugfs uses `csr_dbgfs_ops`.

## Control Flow

- Probe allocates and initializes `idt_89hpesx_dev` in `idt_create_pdev()`, then parses firmware child nodes in `idt_get_fw_data()` to find a supported 24c-style EEPROM child and optional `read-only` state.
- `idt_set_smbus_ops()` selects the fastest supported read and write operations based on adapter functionality, falling back from block to word/byte and then byte-only operations.
- `idt_check_dev()` reads CSR zero and validates the lower vendor ID bits against `PCI_VENDOR_ID_IDT`.
- If an EEPROM child was found, `idt_create_sysfs_files()` creates an `eeprom` binary sysfs file, removes write permission for read-only EEPROMs, and sizes the file to the detected EEPROM ID.
- Sysfs reads and writes call `idt_eeprom_read()` and `idt_eeprom_write()`. These operate one EEPROM byte at a time through the IDT SMBus-slave transaction format.
- EEPROM reads initialize the memory address, read back the command payload, retry while the EEPROM reports not-ready, and report remote errors for NACK/arbitration/misplaced start-stop bits.
- EEPROM writes send one byte and immediately read the same address back to verify the data.
- Debugfs writes parse either a CSR address or `address:value`, update `pdev->csr`, and optionally call `idt_csr_write()`. Debugfs reads call `idt_csr_read()` and print the active CSR address/value pair.

## Dependencies

- Linux I2C/SMBus core and adapter capability flags.
- Firmware node APIs for child EEPROM discovery.
- Sysfs binary attributes and debugfs file operations.
- PCI ID definitions for vendor validation.
- Kernel mutexes, endian helpers, retry/sleep helpers, and string parsing helpers.

## Integration Points

- I2C device IDs and OF compatible strings cover many `idt,89hpes*` switch variants.
- Child firmware nodes compatible with `24c32`, `24c64`, `24c128`, `24c256`, or `24c512` enable EEPROM exposure and set the sysfs file size.
- User space reads or writes `/sys/bus/i2c/devices/<bus>-<addr>/eeprom` when available.
- CSR debugging is exposed beneath the device's I2C debugfs directory using the device name and `csr_dbgfs_ops`.
- The driver depends on adapter SMBus capabilities and adapts its transaction framing accordingly.

## Risks

- EEPROM access is byte-at-a-time with verify-on-write, so large sysfs writes can be slow and sensitive to transient SMBus failures.
- `idt_smb_safe()` retries negative SMBus returns many times, which helps with NACKs but can delay failure reporting.
- CSR debugfs writes are powerful and can mutate switch state with only minimal alignment and range validation.
- Firmware discovery disables EEPROM access if no supported child node is found; board descriptions must be accurate.
- The word transport paths cast unaligned byte buffers to `u16 *`, so architecture alignment behavior matters.

## Test/Build Signals

- Build signal: the file builds as an I2C driver using sysfs and debugfs APIs.
- Probe signal: successful logs include validated IDT VID/DID and, when present, EEPROM size/address information.
- Runtime signal: reading the sysfs `eeprom` file exercises EEPROM address setup, read retries, and SMBus transport selection.
- Write signal: writing sysfs EEPROM data exercises byte write plus readback verification.
- Debug signal: debugfs CSR reads should return `0x<addr>:0x<value>` and writes should reject unaligned or out-of-range CSR addresses.
