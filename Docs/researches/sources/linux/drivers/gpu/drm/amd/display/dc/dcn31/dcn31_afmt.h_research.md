# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_afmt.h

## Purpose
This header describes the DCN31 audio formatter register block and declares construction and memory-power functions.

## Important APIs/Data Structures
`AFMT_DCN31_REG_LIST` lists standard AFMT audio/infoframe registers plus `AFMT_MEM_PWR`. `struct dcn31_afmt_registers` mirrors that list. `DCN31_AFMT_MASK_SH_LIST` and `AFMT_DCN31_REG_FIELD_LIST` define fields for audio info updates, source selection, channel layout, IEC 60958 channel status, sample send, and memory power. `struct dcn31_afmt` embeds `struct afmt base`.

## Control Flow
No runtime control flow is present. The macros expand into per-ASIC register and field tables.

## Dependencies
The header relies on the common AFMT base type being visible through included compilation context and uses generated register macros such as `SRI` and `SE_SF`.

## Integration Points
`afmt31_construct`, `afmt31_poweron`, and `afmt31_powerdown` are consumed by DCN31 resource creation and stream/audio code through the AFMT function table.

## Risks
Because this header does not include an explicit AFMT base header in the snippet, compile success relies on include ordering from users. Field-list mismatch with DCN30 inherited helper expectations can break reused audio routines.

## Test/Build Signals
Build signals are missing type or register-field errors if include ordering or generated definitions are wrong. Runtime signals are successful audio packet setup and memory-power operations on AFMT instances.
