# Research: sources/linux/drivers/gpu/drm/amd/display/dc/optc/dcn32/dcn32_optc.h

## Purpose
This header defines the DCN 3.2 OPTC field mask/shift list and exposes DCN32-specific timing-generator helper prototypes.

## Important APIs/Data Structures
- `OPTC_COMMON_MASK_SH_LIST_DCN3_2(mask_sh)` extends the common OPTC field set with current master enable state, OPTC double-buffer pending, global update lock fields, VUPDATE keepout, DSC start, ODM source and memory fields, and pipe update status.
- Public helpers include `dcn32_timing_generator_init()`, `optc32_set_h_timing_div_manual_mode()`, `optc32_get_odm_combine_segments()`, `optc32_set_odm_bypass()`, and `optc32_wait_odm_doublebuffer_pending_clear()`.

## Control Flow
The header has no runtime control flow. Its macro is expanded by resource code to populate shift and mask tables. The declared helpers are installed into vtables or reused by later DCN implementations.

## Dependencies
It includes `dcn10/dcn10_optc.h` and relies on `SF` being defined by the including register-table code. Consumers must provide register constants for all listed DCN32 fields.

## Integration Points
The field list underpins DCN32 register helper access for timing control, global update locking, ODM, DSC, DRR, and pipe update status. Later implementations such as DCN35 and DCN401 reuse selected DCN32 helpers.

## Risks
The macro is large and tightly coupled to fields referenced by multiple inherited OPTC helpers. Omitting a field can break derived ASICs that use a DCN32 helper but provide a narrower register table. The exported helpers expect `struct timing_generator` instances backed by compatible `struct optc` register metadata.

## Test/Build Signals
Compile signals include successful initialization of DCN32 register masks and prototypes. Runtime signals include readable ODM segment count, successful horizontal timing division manual mode toggles, and no timeout while waiting for ODM double-buffer pending clear.
