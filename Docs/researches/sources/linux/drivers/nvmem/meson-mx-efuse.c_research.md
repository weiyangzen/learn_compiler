# Research: sources/linux/drivers/nvmem/meson-mx-efuse.c

## Purpose
Provides direct MMIO eFuse read support for older Amlogic Meson6/Meson8/Meson8b SoCs.

## Important APIs/data structures
`struct meson_mx_efuse_platform_data` supplies provider name and word size. `struct meson_mx_efuse` keeps base, core clock, and config. Helpers mask register bits, power the block, and read one address through auto-read state machine.

## Control flow
Probe selects match data, maps MMIO, configures read-only NVMEM with SoC word size and 512-byte size, obtains the core clock, and registers. Reads enable clock/power, enable auto-read, iterate addresses, poll busy clear, copy returned words, disable auto-read, then power down.

## Dependencies
Uses bitfield helpers, clock framework, iopoll, MMIO, OF match data, and NVMEM provider APIs.

## Integration points
Supports `amlogic,meson6-efuse`, `amlogic,meson8-efuse`, and `amlogic,meson8b-efuse` with legacy fixed cells.

## Risks
Read failures must still leave hardware disabled; current code disables after loop but exits only after cleanup. Word-size differences affect offsets and partial copies. Timeout at an address aborts the read.

## Test/build signals
Timeout log `Timeout while reading efuse address` indicates hardware state-machine failure. Build coverage follows the platform driver module.
