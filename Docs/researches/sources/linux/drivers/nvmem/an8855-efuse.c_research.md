# Research: sources/linux/drivers/nvmem/an8855-efuse.c

## Purpose
This file implements a read-only NVMEM provider for Airoha AN8855 switch eFuse data exposed through a parent MFD regmap.

## Important APIs/data structures
The driver defines `AN8855_EFUSE_CELL`, `AN8855_EFUSE_DATA0`, `an8855_efuse_read()`, and `an8855_efuse_probe()`. Its `struct nvmem_config` names the device `an8855-efuse`, sets 32-bit stride and word size, sets size to 50 words, and uses regmap bulk read as the backend.

## Control flow
Probe obtains the parent device regmap with `dev_get_regmap()`, fills the NVMEM config with device and private regmap pointers, and registers it with `devm_nvmem_register()`. Reads translate an NVMEM byte offset into `AN8855_EFUSE_DATA0 + offset` and read a whole number of 32-bit words.

## Dependencies
The file depends on platform driver binding, device tree matching, the NVMEM provider API, and regmap support from the parent device. Kconfig restricts it to compile test in the scoped Kconfig.

## Integration points
The compatible string is `airoha,an8855-efuse`. Consumers access the provider through normal NVMEM cells or sysfs if enabled. The driver assumes an MFD parent has already created the register map.

## Risks
The read path ignores byte remainders because it divides `bytes` by `sizeof(u32)`, relying on the core's word-size alignment. Failure to find the parent regmap returns `-ENOENT`. The defined `AN8855_EFUSE_R50O` mask is unused in this file.

## Test/build signals
Build signals require `CONFIG_NVMEM_AN8855_EFUSE` and regmap headers. Runtime signals are successful platform probe under the compatible string, registration of an `an8855-efuse` NVMEM device, and successful aligned 32-bit reads.
