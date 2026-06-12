# Research: sources/linux/drivers/firmware/smccc/soc_id.c

## Purpose
This file registers a Linux SoC bus device using Arm SMCCC `ARCH_SOC_ID` information. It decodes JEP106 implementer identity, implementation-defined SoC ID, revision, and optionally an SMCCC-provided SoC name string.

## Important APIs/Data Structures
Global state includes `soc_dev` and `soc_dev_attr`. Macros decode JEP106 bank, JEP106 ID code, and implementation-defined SoC ID fields. On arm64, `smccc_soc_id_name` stores an optional 136-byte name returned in SMCCC v1.6-style extended registers. The init/exit functions are `smccc_soc_init()` and `smccc_soc_exit()`.

## Control Flow
Module init first requires SMCCC v1.2 or newer. It reads cached SoC ID version and revision from `smccc.c`, skips cleanly if unsupported, rejects negative invalid values, allocates `soc_device_attribute`, formats revision, family, and SoC ID strings, optionally queries the SoC name, then registers a SoC device. Exit unregisters the SoC device and frees attributes.

On arm64, `smccc_soc_name_init()` invokes `ARM_SMCCC_ARCH_SOC_ID` selector 2, copies registers `a1` through `a17` into a fixed string buffer, checks NUL termination through `strnlen()`, and returns a machine string only when nonempty and well formatted.

## Dependencies
The file depends on SMCCC cached discovery helpers, bitfield helpers, sysfs SoC bus support, module init/exit, and arm64 SMCCC 1.2 register invocation for optional name retrieval.

## Integration Points
`smccc.c` populates the cached SoC ID values consumed here. The SoC bus exposes attributes such as family, soc_id, revision, and machine to user space and other kernel consumers.

## Risks
Firmware-provided negative SoC ID values fail probe. The optional name path trusts firmware to NUL-terminate within 136 bytes and ignores improperly formatted names. Static string buffers are used for registered attributes, which is appropriate for module lifetime but not dynamically extensible.

## Test/Build Signals
Build requires `CONFIG_ARM_SMCCC_SOC_ID` and `SOC_BUS`. Runtime signals include an `SMCCC: SOC_ID` log with ID and revision, populated `/sys/devices/soc*` attributes, clean skip when `ARCH_SOC_ID` is unsupported, and clean module unload unregistering the SoC device.
