# Research: sources/linux/arch/mips/mobileye/Kconfig

## Purpose
Defines Kconfig selections for Mobileye EyeQ MIPS SoCs and one optional FIT-image device-tree inclusion for the EyeQ5 development platform.

## Important APIs/data structures
- `choice` under `if EYEQ` selects one of `MACH_EYEQ5`, `MACH_EYEQ6H`, or `MACH_EYEQ6LPLUS`.
- `config FIT_IMAGE_FDT_EPM5` gates inclusion of the EPM5 device tree in the FIT kernel image and depends on `MACH_EYEQ5`.

## Control flow
Kconfig first checks the broader `EYEQ` platform condition, then forces the user to pick a concrete SoC target, defaulting to EyeQ5. A separate boolean allows EyeQ5 builds to bundle the EPM5 board DT into FIT-image packaging.

## Dependencies
Depends on a higher-level `EYEQ` symbol defined elsewhere. The FIT option couples to the image-assembly sources in this directory.

## Integration points
The chosen SoC symbols steer build selection for Mobileye platform code, while `FIT_IMAGE_FDT_EPM5` controls whether `board-epm5.its.S` content is incorporated into the FIT image definition.

## Risks
The file is simple, but it encodes product selection policy. A wrong default or missing dependency would build the wrong board image rather than failing obviously.

## Test/build signals
The strongest signals are the visible config symbols and the explicit `depends on MACH_EYEQ5` for the FIT board option. Validation is through menuconfig/build combinations rather than runtime tests.
