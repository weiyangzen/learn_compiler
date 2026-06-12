# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn20/dcn20_dccg.c

## Purpose

`dcn20_dccg.c` implements the base DCN2 Display Clock Generator behavior. It programs DPP DTO divisors, reads reference clock state, controls FIFO error-detection override, nudges OTG pixel rate, initializes DCCG timing registers, controls clock gating and memory low power, constructs DCCG objects, and destroys them.

## Important APIs/Data Structures

- `dccg2_update_dpp_dto()` programs per-DPP DTO phase/modulo and enable state from requested DPP clock.
- `dccg2_get_dccg_ref_freq()` reads `REFCLK_CNTL` and returns the xtalin frequency as the DCCG reference.
- `dccg2_set_fifo_errdet_ovr_en()`, `dccg2_otg_add_pixel()`, and `dccg2_otg_drop_pixel()` program specific DCCG control bits.
- `dccg2_init()`, `dccg2_refclk_setup()`, `dccg2_allow_clock_gating()`, `dccg2_enable_memory_low_power()`, and `dccg2_is_s0i3_golden_init_wa_done()` provide shared initialization and power controls.
- `dccg2_create()` allocates `struct dcn_dccg`, installs `dccg2_funcs`, and stores register/shift/mask tables.
- `dcn_dccg_destroy()` frees the allocated `dcn_dccg`.

## Control Flow

DTO programming computes `phase / modulo = requested pipe DPP clock / global reference DPP clock`, clamps phase to `0xff`, writes `DPPCLK_DTO_PARAM`, and toggles `DPPCLK_DTO_CTRL`. Initialization writes hardcoded DCN20 time-base and display-clock control values, then clears `REFCLK_CNTL` if present. Creation allocates zeroed memory, initializes the base function table and context, and returns the embedded base object.

## Dependencies

The file includes Linux slab allocation, `reg_helper.h`, `core_types.h`, and `dcn20_dccg.h`. It depends on register helper macros, `struct dccg`, `struct dcn_dccg`, generation register tables, and the function table type.

## Integration Points

DCN20 is the base implementation reused by DCN201, DCN21, DCN30, and DCN301 code in this group. Resource construction passes generation-specific register tables into `dccg2_create()` or related create functions, then hardware sequencing calls through `struct dccg_funcs`.

## Risks

- Hardcoded init constants are documented as specific to a 100 MHz reference clock; reuse on other references requires overrides.
- DTO calculation depends on valid `ref_dppclk`; zero disables DTO and changes pipe clock behavior.
- Register table entries must exist for optional controls before helpers access them.
- `dcn_dccg_destroy()` assumes a non-null pointer to a valid base object.

## Test/Build Signals

Build signals include successful compilation with register macros and all consumers of `dccg2_*` symbols. Runtime signals include correct DPP clock programming, no display corruption after DTO updates, expected reference clock reporting, OTG add/drop pixel behavior, and clean create/destroy paths.
