# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hubbub/dcn10/dcn10_hubbub.c

## Purpose
Implements the DCN1.0 hubbub memory hub backend. It programs watermarks, self-refresh and pstate controls, DCHUB aperture setup, soft reset, DCC capability decisions, and base hubbub function-table construction.

## Important APIs and Data Structures
- `hubbub1_program_watermarks()` coordinates urgent, stutter, and pstate watermark programming.
- `hubbub1_program_urgent_watermarks()`, `hubbub1_program_stutter_watermarks()`, and `hubbub1_program_pstate_watermarks()` convert nanosecond values to refclock cycles and write sets A-D.
- `hubbub1_verify_allow_pstate_change_high()` polls debug status and can force pstate allow on timeout.
- `hubbub1_update_dchub()` programs ZFB/local frame buffer aperture registers.
- DCC helpers compute supported swizzles, bytes per element, detile request sizing, and compression caps.
- `hubbub1_funcs` publishes the implementation through `struct hubbub_funcs`.

## Control Flow
Watermark helpers only lower programmed values when `safe_to_lower` is true; otherwise lower requested values set a pending flag. `program_watermarks()` then programs arbitration saturation/outstanding request thresholds and toggles self-refresh based on debug policy. DCHUB updates switch on frame buffer mode. DCC capability checks reject disabled DCC, unsupported formats/swizzles, half-request-disallowed cases, then fill output block sizes.

## Dependencies
The file depends on `dm_services.h`, DCN1 hubp definitions, `dcn10_hubbub.h`, and `reg_helper.h`. It uses Display Core debug flags, logger macros, `union dcn_watermark_set`, `dchub_init_data`, and DCC surface/capability types.

## Integration Points
DCN1 resource construction calls `hubbub1_construct()` to install this function table. Bandwidth/DML code supplies watermark sets and DCC parameters, while memory initialization code supplies DCHUB aperture data.

## Risks
The pstate verification workaround force-enables pstate allow after timeout, which prevents hangs but can hide deeper hardware or programming issues. Watermark pending semantics require callers to retry when safe to lower. DCHUB update asserts if expected registers are absent. DCC calculations are copied from DML and may drift from canonical logic.

## Test and Build Signals
Runtime signals include stable watermark programming across clock states, no pstate hangs during bandwidth changes, correct ZFB/local aperture setup, DCC enablement matching supported formats, and clean soft reset/global timer behavior.
