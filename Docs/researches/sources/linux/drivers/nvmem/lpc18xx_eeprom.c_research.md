# Research: sources/linux/drivers/nvmem/lpc18xx_eeprom.c

## Purpose
Provides an NVMEM EEPROM driver for NXP LPC18xx/LPC43xx EEPROM memory with both read and write support.

## Important APIs/data structures
`struct lpc18xx_eeprom_dev` stores clock, register window, memory window, value sizing, and NVMEM handle. The NVMEM config uses 4-byte stride/word size, `lpc18xx_eeprom_read()`, and `lpc18xx_eeprom_gather_write()`.

## Control flow
Probe maps named `reg` and `mem` resources, enables the EEPROM clock, obtains and asserts reset, programs clock divider and auto-program mode, powers down the EEPROM, then registers NVMEM. Reads power up, delay for wake, copy 32-bit words, and power down. Writes reject the final initialization page, power up, write one word at a time, wait for end-of-program, and power down.

## Dependencies
Uses platform resources, clock framework, reset controller, MMIO accessors, sleep/delay helpers, and devm NVMEM registration.

## Integration points
Consumers access the EEPROM through NVMEM cells. Device tree must expose named memory resources and an `eeprom` clock for `nxp,lpc1857-eeprom`.

## Risks
The static `lpc18xx_nvmem_config` is mutated at probe time, so multiple instances would share mutable config state. Write callbacks assume word-sized aligned buffers. Errors during write can leave the EEPROM powered on because the function returns before the final power-down path.

## Test/build signals
Build is via the platform driver module. Runtime diagnostics include failed resource/clock/reset messages and timeout from `lpc18xx_eeprom_busywait_until_prog()`.
