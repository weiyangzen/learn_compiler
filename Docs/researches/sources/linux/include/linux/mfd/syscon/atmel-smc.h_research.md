# Research: sources/linux/include/linux/mfd/syscon/atmel-smc.h

## Purpose
This header defines Atmel SMC/HSMC chip-select timing structures, bit fields, and helper APIs for applying static memory timings.

## Important APIs and Data Structures
The dominant symbol family is `ATMEL_SMC` across 121 lines. Representative macros/constants: `ATMEL_SMC_SETUP`, `ATMEL_HSMC_SETUP`, `ATMEL_SMC_PULSE`, `ATMEL_HSMC_PULSE`, `ATMEL_SMC_CYCLE`, `ATMEL_HSMC_CYCLE`, `ATMEL_SMC_NWE_SHIFT`, `ATMEL_SMC_NCS_WR_SHIFT`, `ATMEL_SMC_NRD_SHIFT`, `ATMEL_SMC_NCS_RD_SHIFT`, `ATMEL_SMC_MODE`, `ATMEL_HSMC_MODE`, `ATMEL_SMC_MODE_READMODE_MASK`, `ATMEL_SMC_MODE_READMODE_NCS`, `ATMEL_SMC_MODE_READMODE_NRD`, `ATMEL_SMC_MODE_WRITEMODE_MASK`, and 33 more. Enums and enum-style groups: none declared in this header. Defined structs: `atmel_hsmc_reg_layout`, `atmel_smc_cs_conf`. Callable interfaces or inline helpers: `atmel_smc_cs_conf_init`, `atmel_hsmc_get_reg_layout`.

## Control Flow
Consumers include the header, initialize any shared objects such as `atmel_hsmc_reg_layout`, `atmel_smc_cs_conf`, then call exported helpers such as `atmel_smc_cs_conf_init`, `atmel_hsmc_get_reg_layout` around regmap or bus operations. The constants determine which register offsets, masks, and enum IDs are used for each runtime path.

## Dependencies
Direct includes are `linux/bits.h`, `linux/types.h`. It references kernel-facing types such as `device_node`, `regmap`. The constants are meant for syscon/regmap users that already obtained a system-controller regmap.

## Integration Points
Integration points include device-tree compatible and phandle lookups, platform drivers that request syscon regmaps, and subsystem code that updates shared SoC control registers.

## Risks
The main risk is treating these constants as generic when they are tied to specific silicon register layouts and bit meanings. Syscon registers are often shared across subsystems, so read-modify-write users must preserve unrelated bits and coordinate ownership.

## Test and Build Signals
Build and test signals include the header compiles for every enabled consumer; enum IDs remain in sync with driver tables; register masks are used with the expected regmap width and access permissions; call sites build against helper prototypes such as `atmel_smc_cs_conf_init`, `atmel_hsmc_get_reg_layout`; device-tree compatible/phandle lookups resolve to the intended regmap.
