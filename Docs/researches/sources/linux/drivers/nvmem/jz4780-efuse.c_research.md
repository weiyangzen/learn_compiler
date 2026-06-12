# Research: sources/linux/drivers/nvmem/jz4780-efuse.c

## Purpose
This file implements a read-only NVMEM provider for Ingenic JZ4780 eFuse memory.

## Important APIs/data structures
`struct jz4780_efuse` stores device, regmap, and clock. Register constants describe EFUSE control/config/status/data registers. `jz4780_efuse_read()` reads fixed 32-byte chunks. `jz4780_efuse_nvmem_config` exposes 1024 bytes with byte stride and read callback.

## Control flow
Probe maps registers, initializes an MMIO regmap, obtains/enables the clock with a devm cleanup action, calculates read timing fields from the clock rate, programs EFUCFG, copies the template config, and registers NVMEM. Reads align each request down to a 32-byte chunk, issue a read command, poll for read completion, bulk-read eight data words, and copy the requested slice from the chunk buffer.

## Dependencies
The driver depends on platform/OF matching, MMIO regmap, clocks, polling helpers, timers/constants, and the NVMEM provider API.

## Integration points
It binds to `ingenic,jz4780-efuse` and provides `jz4780-efuse` NVMEM cells or sysfs content. Kconfig selects `REGMAP_MMIO`.

## Risks
Clock-derived timing must fit the hardware's 4-bit read adjustment/strobe fields; unsupported clock rates reject probe. Reads always fetch 32-byte chunks, so control length and chunk alignment must match hardware. The driver intentionally does not support writes.

## Test/build signals
Build signals require `CONFIG_NVMEM_JZ4780_EFUSE` and REGMAP_MMIO. Runtime signals include successful timing programming, poll completion within timeout, correct 1024-byte provider size, and reads matching known factory eFuse contents.
