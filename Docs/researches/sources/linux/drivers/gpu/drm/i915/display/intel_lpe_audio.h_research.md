# Research: sources/linux/drivers/gpu/drm/i915/display/intel_lpe_audio.h

## Purpose
Declares the LPE audio bridge API and provides no-op stubs when i915-specific code is not compiled.

## Important APIs and Data Structures
Declares `intel_lpe_audio_init()`, `intel_lpe_audio_teardown()`, `intel_lpe_audio_irq_handler()`, and `intel_lpe_audio_notify()`. Forward-declares `enum port`, `enum transcoder`, and `struct intel_display`.

## Control Flow
Display initialization calls init, interrupt dispatch forwards IRQs, audio state updates call notify, and teardown releases bridge resources. In non-`I915` builds, init returns `-ENODEV` and other calls are no-ops.

## Dependencies
Header-level dependency is Linux types. Concrete implementation depends on platform-device and IRQ infrastructure.

## Integration Points
Used by display audio and IRQ code without forcing all consumers to compile LPE bridge internals.

## Risks
Stub behavior means callers must tolerate `-ENODEV` as normal absence of LPE audio.

## Test and Build Signals
Build both `I915` and non-`I915` configurations and verify callers do not depend on side effects when stubs are active.
