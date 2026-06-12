# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn21/dcn21_dccg.c

## Purpose

`dcn21_dccg.c` implements DCN21-specific DCCG behavior. It overrides DPP DTO programming to use frequency-scaled phase/modulo values suitable for firmware power management and wraps initialization to preserve an S0i3 golden-init marker.

## Important APIs/Data Structures

- `dccg21_update_dpp_dto()` computes modulo from `ref_dppclk / 10000`, phase from requested DPP clock, clamps phase to modulo, and keeps DTO enabled even for unused pipes with phase 10.
- `dccg21_init()` skips `dccg2_init()` if `dccg2_is_s0i3_golden_init_wa_done()` detects the BIOS marker.
- `dccg21_funcs` uses DCN21 overrides for DTO and init while reusing DCN20 helpers for other controls.
- `dccg21_create()` allocates `struct dcn_dccg`, installs the DCN21 function table, and stores register metadata.

## Control Flow

When `ref_dppclk` exists, DTO update calculates register values in 10 MHz units, writes phase/modulo, enables the DTO, and records the requested pipe clock. Initialization first checks the S0i3 marker in `MICROSECOND_TIME_BASE_DIV`; if present, it returns without overwriting the marker, otherwise it runs base DCN20 init.

## Dependencies

The file includes `reg_helper.h`, `core_types.h`, `dcn20/dcn20_dccg.h`, and `dcn21_dccg.h`. It depends on shared DCN20 register structures and helper functions.

## Integration Points

DCN21 resource construction uses this constructor so generic DCCG callers get DCN21-specific DTO power behavior and S0i3 resume handling through the common function table.

## Risks

- DTO math assumes `ref_dppclk` is at least 10000 kHz; otherwise modulo can be zero.
- The unused-pipe phase of 10 is a hardware workaround and must remain valid for all DCN21 variants.
- Accidentally calling base init directly would destroy the S0i3 marker and break the golden-init workaround.

## Test/Build Signals

Build signals include linking against DCN20 shared helpers. Runtime signals include correct DPP clock division, no corruption when requested phase would exceed modulo, successful S0i3 resume marker preservation, and normal mode programming after init.
