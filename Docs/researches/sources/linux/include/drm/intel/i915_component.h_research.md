# Research: sources/linux/include/drm/intel/i915_component.h

## Purpose
Declares Intel component binding types used for cross-driver services such as audio, HDCP, PXP, GSC proxy, and late binding, plus the i915 audio component payload.

## Important APIs/Data Structures
`enum i915_component_type` assigns component IDs. `MAX_PORTS` is 9 and must remain synchronized with i915 port sizing. `struct i915_audio_component` embeds `struct drm_audio_component` and carries per-port audio sample rates.

## Control Flow
There is no executable flow. Component providers and consumers use the type IDs to bind services, and the audio component gives the HDA side direct access to display-audio state exposed by i915.

## Dependencies
Depends on `drm_audio_component.h`; all other content is local constants and a small wrapper structure.

## Integration Points
Integrates i915 with external component drivers. The audio structure is the direct bridge to HDA, while the enum values identify other service interfaces declared in neighboring Intel headers.

## Risks
`MAX_PORTS` drift from the real i915 port enum would corrupt array indexing. Component IDs are cross-driver contracts and should not be renumbered casually.

## Test/Build Signals
Build signals are component enum and struct visibility to both provider and consumer modules. Runtime signals include successful component bind/unbind and correct per-port audio sample-rate propagation.
