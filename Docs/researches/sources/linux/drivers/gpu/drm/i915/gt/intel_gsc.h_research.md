# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gsc.h

## Purpose
`intel_gsc.h` defines the Graphics Security Controller state embedded in an i915 GT and declares GSC lifecycle and interrupt entry points.

## Important APIs/data structures
The header defines `INTEL_GSC_NUM_INTERFACES` as two and `GSC_IRQ_INTF(_x)` as the GT interrupt bit mapping for HECI interfaces. `struct intel_gsc` contains an array of `intel_gsc_intf` entries, each storing the MEI auxiliary device pointer, optional GEM object for scratch or extended operational memory, IRQ descriptor number, and interface id. Public functions are `intel_gsc_init()`, `intel_gsc_fini()`, and `intel_gsc_irq_handler()`.

## Control flow
Driver init calls `intel_gsc_init()` to create per-interface auxiliary devices when supported. GT interrupt handling passes GSC interrupt bits to `intel_gsc_irq_handler()`. Driver teardown calls `intel_gsc_fini()` to delete auxiliary devices, free IRQ descriptors, and release memory.

## Dependencies
The header includes Linux integer types and forward-declares `drm_i915_private`, `intel_gt`, and `mei_aux_device`, keeping the public structure lightweight.

## Integration points
It is the shared contract between GT initialization, GT IRQ demultiplexing, the GSC implementation, and MEI auxiliary consumers.

## Risks
The interface count and interrupt bit encoding must match hardware and `intel_gsc.c`. The embedded GEM object pointer is owned by the GSC lifecycle and must not be freed elsewhere.

## Test/build signals
Build coverage checks that GT code can embed and call the GSC interface without pulling in MEI internals. Runtime signals include correct interrupt routing and balanced init/fini of both interface slots.
