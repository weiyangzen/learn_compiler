# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_abm.h

## Purpose
This header defines the DCE/DCN ABM register lists, field shift/mask lists, register-table structures, concrete `struct dce_abm`, and create/destroy APIs. It is the register-map contract used by `dce_abm.c` and by resource code for multiple hardware generations.

## Important APIs and Data Structures
- Register-list macros include `ABM_COMMON_REG_LIST_DCE_BASE()`, `ABM_DCE110_COMMON_REG_LIST()`, `ABM_DCN10_REG_LIST(id)`, `ABM_DCN20_REG_LIST()`, `ABM_DCN301_REG_LIST(id)`, `ABM_DCN302_REG_LIST(id)`, and `ABM_DCN30_REG_LIST(id)`.
- Field-list macros include `ABM_COMMON_MASK_SH_LIST_DCE_COMMON_BASE()`, generation-specific masks from DCE110 through DCN42, and shared aliases such as `ABM_MASK_SH_LIST_DCN35(mask_sh)`.
- `ABM_REG_FIELD_LIST(type)` defines fields shared by `struct dce_abm_shift` and `struct dce_abm_mask`.
- `struct dce_abm_registers` stores register offsets/addresses used by the implementation.
- `struct dce_abm` embeds `struct abm base` plus register, shift, and mask table pointers.
- Public APIs are `dce_abm_create()` and `dce_abm_destroy()`.

## Control Flow
The header has no runtime flow. Its macros expand into static register and mask/shift tables in hardware resource files. The implementation then dereferences those tables through `REG`, `FN`, and other register helper macros.

## Dependencies
It includes `abm.h` for the generic ABM interface. It depends on generated register symbols and macro helpers such as `SR`, `SRI`, `NBIO_SR`, and generation-specific ABM register names. Consumers must provide compatible `dc_context` and ABM function-table infrastructure.

## Integration Points
The header supports both legacy DCE and multiple DCN generations. Resource constructors select the right register-list and mask-list macro for an ASIC and pass the resulting tables to `dce_abm_create()`. The newer DCN401/DCN42 mask lists include ACE piecewise-linear and histogram readback fields used by more advanced ABM/DMUB paths even though `dce_abm.c` uses only a subset.

## Risks
Because one structure covers many generations, missing or unused fields can be easy to overlook. Generation macros differ in whether they include master communication fields and ACE threshold fields, so the wrong macro can cause invalid DMCU communication or incomplete ABM control. Some fields are present for newer hardware but not used by the DCE implementation, increasing drift risk between DMUB ABM and DCE ABM paths.

## Test and Build Signals
Build signals include successful expansion of the selected ABM register and mask lists for each ASIC generation. Runtime signals include valid register addresses for DMCU communication, sample-rate setup, backlight current/target/user registers, histogram/LS threshold fields, BIOS scratch updates, and newer ACE/histogram fields where generation-specific ABM paths use them.
