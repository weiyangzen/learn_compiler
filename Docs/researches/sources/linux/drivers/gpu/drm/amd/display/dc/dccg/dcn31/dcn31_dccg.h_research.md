# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dccg/dcn31/dcn31_dccg.h

## Purpose
This header defines the DCN 3.1 DCCG register list, field shift/mask list, and public constructor/prototype surface for the matching implementation. It adapts the generic `struct dcn_dccg` register-table mechanism to DCN 3.1 hardware blocks.

## Important APIs and Data Structures
- `DCCG_REG_LIST_DCN31()` enumerates the registers needed by DCN 3.1 DCCG code, including DPP DTOs, HDMI/DP stream clocks, SYMCLK32 controls, OTG pixel rate controls, DTB/audio DTOs, DSC DTOs, gate-disable controls, and time-base registers.
- `DCCG_MASK_SH_LIST_DCN31(mask_sh)` binds register field names to generated shift/mask initializers.
- Public APIs include `dccg31_create()`, `dccg31_init()`, SYMCLK32 SE/LE controls, PHY symbol clock control, audio/DTB DTO programming, DPP DTO updates, reference-frequency lookup, DP stream clock routing, OTG pixel add/drop, DSC clock enable/disable, display-clock change mode, and register-state reading.

## Control Flow
The header does not execute logic, but it controls compile-time expansion of register and field tables. The implementation uses these fields through `REG_*` macros, so missing entries in this header become compile errors or invalid table fields when a DCN31 resource definition is built.

## Dependencies
It includes `dcn30/dcn30_dccg.h` for base DCCG types, shared macros, enums, and structures. It depends on generated register headers to provide symbols referenced by `SR`, `DCCG_SRII`, `DCCG_SF`, `DCCG_SFI`, and `DCCG_SFII`.

## Integration Points
DCN ASIC resource files instantiate this macro list into concrete `dccg_registers`, `dccg_shift`, and `dccg_mask` tables and pass them into `dccg31_create()`. Later headers, including DCN 3.14, 3.2, 3.5, and 4.x, include or extend this header to reuse function prototypes and baseline register-field conventions.

## Risks
The register macro list must remain synchronized with the implementation. Some fields used by `dccg31_read_reg_state()` are not declared here, which indicates the diagnostic reader expects broader table definitions in some consumers. Array-style field initializers require the instance count and indices to match hardware limits.

## Test and Build Signals
Positive build signals are successful expansion in DCN 3.1 resource compilation and no missing register-field symbols. Runtime coverage is indirect: functions declared here should be reachable through the `dccg_funcs` table and exercise all listed register fields without invalid register addresses.
