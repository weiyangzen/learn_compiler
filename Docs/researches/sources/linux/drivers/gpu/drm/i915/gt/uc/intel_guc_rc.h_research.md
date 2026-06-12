# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_rc.h

## Purpose
`intel_guc_rc.h` declares GuC RC support/selection helpers and enable/disable APIs.

## Important APIs/Data Structures
It exports `intel_guc_rc_init_early()`, `intel_guc_rc_enable()`, and `intel_guc_rc_disable()`. Inline helpers expose `intel_guc_rc_is_supported()`, `intel_guc_rc_is_wanted()`, and `intel_guc_rc_is_used()`.

## Control Flow
The inline selection flow is: supported state is populated during early init, wanted means GuC submission is selected and RC is supported, and used means GuC submission is active and RC is wanted.

## Dependencies
It includes `intel_guc_submission.h` for `struct intel_guc` visibility and `intel_guc_submission_is_used()`.

## Integration Points
UC power-management and init code can gate GuC RC actions with these helpers before calling enable/disable.

## Risks
The helpers rely on early init having already populated `guc->rc_supported` and `guc->rc_selected`. Using them too early can report default false state.

## Test/Build Signals
Compilation validates access to GuC fields and submission helper prototypes. Runtime validation comes from feature gating and successful RC enable/disable GuC actions.
