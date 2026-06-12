# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn301/dcn301_dccg.c

## Purpose

`dcn301_dccg.c` provides the DCN301 DCCG constructor and function table. It reuses DCN20 behavior while binding DCN301-specific register and mask tables.

## Important APIs/Data Structures

- `dccg301_funcs` maps DTO update, reference frequency, FIFO override, OTG add/drop pixel, init, refclk setup, clock gating, memory low power, and S0i3 marker check to DCN20 helpers.
- `dccg301_create()` allocates `struct dcn_dccg`, installs `dccg301_funcs`, and stores register metadata.

## Control Flow

Construction follows the common DCCG pattern: allocate zeroed memory, handle failure, initialize the embedded base object with context and function table, assign register/shift/mask tables, and return the base pointer. All runtime behavior dispatches to reused DCN20 implementations.

## Dependencies

The file includes `reg_helper.h`, `core_types.h`, and `dcn301_dccg.h`. The header brings in common DCN20 DCCG structures and helper declarations.

## Integration Points

DCN301 resource construction calls `dccg301_create()` to connect DCN301 register lists to the generic DCCG interface consumed by display resource and clock programming code.

## Risks

- DCN20 helper reuse requires DCN301 register semantics to be compatible.
- The DCN301 register list has fewer DPP DTO instances than some later generations; callers must not access unsupported instances.
- Constructor failure must be propagated by resource initialization.

## Test/Build Signals

Build signals include successful compilation with DCN301 resource tables and DCN20 helper symbols. Runtime signals include correct DCCG init, DPP DTO operation for supported pipes, and memory low-power/clock-gating controls on DCN301.
