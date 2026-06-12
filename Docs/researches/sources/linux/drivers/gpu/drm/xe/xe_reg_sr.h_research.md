# Research: sources/linux/drivers/gpu/drm/xe/xe_reg_sr.h

## Purpose
Declares register save/restore APIs for initialization, population, application, dumping, and validation.

## Important APIs/Data Structures
- `xe_reg_sr_init()`, `xe_reg_sr_add()`, `xe_reg_sr_apply_mmio()`.
- Diagnostic helpers: `xe_reg_sr_dump()`, `xe_reg_sr_readback_check()`, `xe_reg_sr_lrc_check()`.
- `xe_reg_sr_apply_whitelist()` is declared as a whitelist-related application hook.

## Control Flow
No implementation is present; callers initialize an `xe_reg_sr`, add entries through RTP or direct calls, apply to hardware/LRC, and optionally validate.

## Dependencies
Forward-declares Xe device, GT, hardware engine, save/restore structs, and DRM printer.

## Integration Points
Used by RTP, whitelist, GT initialization, engine context setup, and debug/validation paths.

## Risks
The declaration set must stay synchronized with implementations; callers must supply valid `xe_reg_sr_entry` masks that do not conflict with existing entries.

## Test/Build Signals
Compiler coverage checks the API against implementation and users.
