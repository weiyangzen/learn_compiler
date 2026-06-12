# Research: sources/linux/include/sound/hda_i915.h

## Purpose
This header declares the Intel i915-specific HDA audio component glue. It is a compatibility wrapper around the generic HDA component bridge for setting display-audio BCLK, initializing the component link, and exiting it.

## Important APIs/Data Structures
The exported APIs are `snd_hdac_i915_set_bclk`, `snd_hdac_i915_init`, and `snd_hdac_i915_exit`. All operate on `struct hdac_bus`. The header includes `hda_component.h`, so it inherits the DRM audio-component bridge concepts.

## Control Flow
An HDA controller driver calls the i915 init path during probe to connect with Intel display audio support. BCLK may be set during controller setup or resume. Exit is called during driver teardown. If `CONFIG_SND_HDA_I915` is disabled, inline stubs compile callers while returning `-ENODEV` for init/exit and no-op for BCLK setup.

## Dependencies
The compile-time behavior is gated by `CONFIG_SND_HDA_I915`. The only local dependency is `hda_component.h`, which brings in the HDA bus type and DRM component declarations.

## Integration Points
This header integrates HDA controllers with Intel graphics display audio, especially HDMI/DP paths that require GPU coordination for clocks, ELD, and display power. It is a narrow hardware-specific entry point over the generic component API.

## Risks
Callers must tolerate missing i915 support. Clock setup at the wrong point in probe or resume can break display audio. Since the functions are optional and stubbed, runtime behavior can differ sharply across configs even though code builds.

## Test/Build Signals
Build signals are coverage with `CONFIG_SND_HDA_I915=y/m` and disabled. Runtime signals include successful HDA controller probe on Intel display-audio systems, HDMI/DP audio enumeration, stable resume, and lack of `-ENODEV` surprises in required paths.
