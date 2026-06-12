# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_bios.h

## Purpose
This header defines legacy Nouveau display BIOS structures, ROM access macros, DCB limits, output/connector records, and exported BIOS parsing/script helpers used by display code.

## Important APIs/Data Structures
- Data structures: `nouveau_drm`, `bit_entry`, `drm_device`, `dcb_table`, `dcb_output`, `nvbios`, `dcb_connector_table_entry`, `drm_display_mode`.
- Enums: `nouveau_or`, `LVDS_script`.
- Functions/prototypes: `bit_table`, `olddcb_outp_foreach`, `nouveau_bios_init`, `nouveau_bios_takedown`, `nouveau_run_vbios_init`, `nouveau_bios_connector_entry`, `nouveau_bios_fp_mode`, `nouveau_bios_parse_lvds_table`, `run_tmds_table`, `call_lvds_script`.
- Macros/constants: `__NOUVEAU_DISPBIOS_H__`, `DCB_MAX_NUM_ENTRIES`, `DCB_MAX_NUM_I2C_ENTRIES`, `DCB_MAX_NUM_GPIO_ENTRIES`, `DCB_MAX_NUM_CONNECTOR_ENTRIES`, `DCB_LOC_ON_CHIP`, `ROM16`, `ROM32`, `ROMPTR`.

## Control Flow
The header has no executable flow, but its macros and prototypes shape VBIOS parsing: callers initialize BIOS state, parse connector/output entries, query FP modes, and run LVDS/TMDS scripts through the implementation in `nouveau_bios.c`.

## Dependencies
- Includes: `<subdev/bios.h>`, `<subdev/bios/dcb.h>`, `<subdev/bios/conn.h>`.
- Type dependencies: NVKM BIOS byte readers and versioned VBIOS table layouts; Nouveau DRM client, connector, channel, and GEM state.

## Integration Points
Integrated by the matching Nouveau C implementation and by DRM call sites that need the declared helper functions or shared state.

## Risks
Risks are mostly interface drift between this header and its C implementation or callers.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Runtime validation comes indirectly through NVKM object/subdevice/device initialization and teardown paths.
