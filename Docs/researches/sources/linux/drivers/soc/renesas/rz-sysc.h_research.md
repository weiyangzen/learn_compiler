# Research: sources/linux/drivers/soc/renesas/rz-sysc.h

## Purpose
Defines the shared data contract between the Renesas RZ SYSC core and SoC-specific SYS/SYSC data files.

## Important APIs/Data Structures
- `struct rz_sysc_soc_id_init_data` describes family name, expected ID, DEVID offset, revision/specific-ID masks, and optional print callback.
- `struct rz_sysc_init_data` provides SoC ID data, regmap readable/writeable callbacks, and maximum register offset.
- Extern declarations expose `rzg3e_sys_init_data`, `rzg3l_sysc_init_data`, `rzg3s_sysc_init_data`, `rzv2h_sys_init_data`, and `rzv2n_sys_init_data`.

## Control Flow
This header has no runtime flow. The core includes it to consume descriptors, while leaf files include it to define descriptors and callbacks matching the declared structures.

## Dependencies
Depends on `linux/device.h`, `linux/sys_soc.h`, and `linux/types.h` for callback and field types.

## Integration Points
It is the integration boundary for all listed RZ SYS/SYSC files and `rz-sysc.c`. The optional `print_id` callback lets leaf files extend the core's generic SoC detection log without duplicating probe code.

## Risks
Changing structure layout or extern names affects all SoC data files and the core. The header names `writeable_reg` before `readable_reg` in the structure, so initializer field names are important for clarity and correctness.

## Test/Build Signals
Build validation is successful compilation of the core plus each enabled SoC data file. Type checking catches callback signature mismatches and missing extern definitions.
