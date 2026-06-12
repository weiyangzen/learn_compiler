# Research: sources/linux/drivers/media/pci/solo6x10/solo6x10-eeprom.c

## Purpose
This file bit-bangs the SOLO6x10 EEPROM control register to enable writes, read 16-bit words, and write 16-bit words. It is used by core sysfs EEPROM access.

## Important APIs/data structures
- `solo_eeprom_ewen()` sends EEPROM write-enable or write-disable commands and clocks response bits.
- `solo_eeprom_read()` reads a 16-bit big-endian word at a six-bit EEPROM address.
- `solo_eeprom_write()` writes a 16-bit big-endian word and polls for completion.
- Internal helpers `solo_eeprom_reg_read()`, `solo_eeprom_reg_write()`, and `solo_eeprom_cmd()` manipulate `SOLO_EEPROM_CTRL`.
- Command constants define EWEN/EWDS, READ, WRITE, and ERASE opcodes with `ADDR_LEN` 6.

## Control flow
Commands begin by enabling EEPROM access and chip select, then clocking opcode/address bits from high to low through `EE_DATA_WRITE` and `EE_SHIFT_CLK`. Reads clock 16 bits from `EE_DATA_READ` and deassert chip select. Writes send 16 data bits, toggle chip select, re-enable, then poll up to 10000 iterations for ready before deasserting chip select.

## Dependencies
The file depends on `solo6x10.h` for `struct solo_dev`, `SOLO_EEPROM_CTRL`, `SOLO_EEPROM_ACCESS_EN`, `SOLO_EEPROM_ENABLE`, and `solo_reg_read/write()`. It uses `udelay(100)` for timing.

## Integration points
`solo6x10-core.c` sysfs `eeprom_show()` and `eeprom_store()` call these functions. The `full_eeprom` module parameter controls whether sysfs accesses only the top 64 bytes or the full 128 bytes.

## Risks
EEPROM writes can permanently alter card data; core mitigates this by defaulting to the top 64 bytes only. `solo_eeprom_write()` returns `!retval`, so return semantics are inverted relative to many kernel helpers: zero means ready/success and nonzero indicates failure. Timing is fixed delay-based and may be sensitive to hardware variance. Address length is fixed at six bits, matching 64 words/128 bytes only.

## Test/build signals
Build requires exported prototypes in `solo6x10.h`. Runtime tests should read EEPROM sysfs and compare stable data across reads, write a guarded test word only when safe hardware is available, and verify write-enable is disabled afterward. Failure signals include timeout-like nonzero write returns or all-zero/all-one EEPROM reads.
