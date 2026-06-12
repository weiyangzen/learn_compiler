# Research: sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn21/hw_translate_dcn21.c

## Purpose
Translates DCN 2.1 GPIO offsets and masks to DAL GPIO IDs/enums and back to pin-info records.

## Important APIs/Data Structures
Exports `dal_hw_translate_dcn21_init(struct hw_translate *tr)` and installs `offset_to_id`/`id_to_offset` in a static function table.

## Control Flow
The forward path decodes generic, HPD, GSL, and DDC offsets using Renoir base offsets. The reverse path maps DDC data/clock, generic A-D, HPD1-6, and GSL IDs, then derives Y/EN/MASK offsets and masks.

## Dependencies
Uses DCN 2.1 offset/mask headers and Renoir IP offsets.

## Integration Points
Called via `gpio_service.c` for DDC creation, IRQ creation, generic mux creation, and pin information on DCN2.1 ASICs.

## Risks
Sync and VIP are explicitly unsupported. GSL pin counts are zero in the paired factory, so any GSL translation path may be unusable through normal service open.

## Test/Build Signals
Compilation confirms register symbols. Runtime tests should verify DDC and HPD mapping for the actual Renoir GPIO register layout.
