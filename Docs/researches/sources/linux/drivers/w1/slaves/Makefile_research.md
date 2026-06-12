# Research: sources/linux/drivers/w1/slaves/Makefile

## Purpose
`slaves/Makefile` maps each 1-Wire slave Kconfig symbol to the object file that implements that family driver.

## Important APIs/data structures
- `obj-$(CONFIG_W1_SLAVE_THERM) += w1_therm.o`
- `obj-$(CONFIG_W1_SLAVE_SMEM) += w1_smem.o`
- Per-device object entries for DS2405, DS2406, DS2408, DS2413, DS2423, DS2430, DS2431, DS2433, DS2438, DS250x, DS2780, DS2781, DS2805, DS28E04, and DS28E17.

## Control flow
- Kbuild includes an object when the corresponding configuration symbol is built-in or module.
- Objects using `module_w1_family()` register one family during module init.
- Objects with multiple families, such as `w1_therm.o`, `w1_smem.o`, `w1_ds2433.o`, and `w1_ds250x.o`, perform manual registration internally.

## Dependencies
- Depends on symbols declared in `sources/linux/drivers/w1/slaves/Kconfig`.
- Individual objects depend on the w1 core exported APIs.
- Some objects also depend on CRC16, I2C, NVMEM, platform device, or HWMON support as declared or guarded in their source.

## Integration points
- This file is the build link between Kconfig selection and runtime family modules.
- Module names here must match aliases expected by `request_module("w1-family-0x%02X", family)`.
- Parent `drivers/w1/Makefile` must descend into `slaves/` for these entries to build.

## Risks
- A missing or mismatched object entry makes a configured family unavailable at runtime.
- Adding a driver without a matching Kconfig entry or module alias prevents normal configuration and autoload behavior.
- Multi-family objects must remain internally consistent with their single Makefile entry.

## Test/build signals
- `make M=drivers/w1/slaves` or a full kernel build should compile objects selected by `CONFIG_W1_SLAVE_*`.
- Module artifacts should be named after the listed objects.
- Runtime autoload depends on the compiled modules exposing the proper `MODULE_ALIAS("w1-family-*")` strings.
