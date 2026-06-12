# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/komeda_private_obj.c

## Purpose
This file registers Komeda pipelines and hardware components as DRM private objects so atomic commits can track non-DRM hardware resources with old/new state.

## Important APIs/data structures
Exported APIs are `komeda_kms_add_private_objs()` and `komeda_kms_cleanup_private_objs()`. For each component kind, it defines DRM private-state create, duplicate, and destroy callbacks. It handles layer, scaler, compiz, splitter, merger, improc, timing controller, and pipeline private states.

## Control flow
During KMS attach, `komeda_kms_add_private_objs()` walks every discovered pipeline and initializes a private object for the pipeline and each present component. Atomic duplicate callbacks copy the previous typed state, then reset transient bindings/input-change fields so validation can rebuild the new commit. Cleanup walks `mode_config.privobj_list` and finalizes every private object.

## Dependencies
It depends on generic Komeda device/KMS/pipeline structures and DRM atomic private object APIs.

## Integration points
`komeda_pipeline_state.c` obtains and mutates these private states during atomic checks. CRTC and plane code rely on them to detect busy resources, changed inputs, active component masks, and disable requirements.

## Risks
Create/duplicate callbacks must initialize `component` or `pipe` backpointers correctly. Resetting `affected_inputs`, `active_inputs`, and `changed_active_inputs` controls dirty updates; mistakes can skip register writes or disable live inputs. Cleanup must run after mode config teardown paths without leaving private objects registered.

## Test/build signals
Signals include successful KMS attach, repeated atomic commits without state leaks, correct component updates after input changes, and clean detach without private-object warnings.
