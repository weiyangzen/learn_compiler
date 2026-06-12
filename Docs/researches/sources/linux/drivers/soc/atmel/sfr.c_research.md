# Research: sources/linux/drivers/soc/atmel/sfr.c

## Purpose
Implements an Atmel SAMA5D2/SAMA5D4 Special Function Register driver that exposes the serial-number registers through nvmem and adds their value to kernel randomness.

## Important APIs/data structures
`struct atmel_sfr_priv` stores the syscon regmap. `atmel_sfr_nvmem_config` defines a read-only nvmem provider named `atmel-sfr`, word size and stride 4, size 8 bytes, and `atmel_sfr_read()` as the read callback.

## Control flow
Probe allocates private state, obtains the node's syscon regmap, fills nvmem config device/private pointers, registers the nvmem provider, reads the 8-byte serial number from `SFR_SN0`, and passes it to `add_device_randomness()` if read succeeds.

## Dependencies
Depends on platform/OF, syscon/regmap, nvmem provider APIs, and kernel randomness APIs.

## Integration points
Binds to `atmel,sama5d2-sfr` and `atmel,sama5d4-sfr`. Userspace and kernel consumers can read the serial-number cells through the nvmem framework.

## Risks
`atmel_sfr_nvmem_config` is static and mutated at probe time; multiple instances would share config storage. Reads assume byte counts are multiples of four due to nvmem stride/word size. Probe returns the serial read result, so a failed randomness read after successful nvmem registration fails the probe.

## Test/build signals
Build requires `CONFIG_AT91_SOC_SFR`. Runtime signals include nvmem provider registration, readable serial cells, and no probe failure on supported DT nodes.
