# Research: sources/linux/drivers/gpu/drm/i915/display/intel_hotplug.h

## Purpose
Declares the platform-independent hotplug API used by display initialization, IRQ decoding, DP code, connector detection paths, and debugfs registration.

## Important APIs and Data Structures
The header forward-declares `enum port`, `struct intel_connector`, `struct intel_digital_port`, `struct intel_display`, and `struct intel_encoder`. It exports HPD polling lifecycle functions, the generic encoder hotplug helper, IRQ entry points, HPD pin default mapping, pin blocking/unblocking helpers, debugfs registration, and detection-work gating helpers.

## Control Flow
Callers typically initialize work with `intel_hpd_init_early()`, enable HPD hardware through `intel_hpd_init()`, feed decoded IRQs to `intel_hpd_irq_handler()`, and use `intel_hpd_cancel_work()`/poll helpers during suspend, unload, or runtime PM transitions. Encoder-specific operations can block or unblock a shared HPD pin around sensitive operations.

## Dependencies
Depends only on Linux integer types at the header level. The concrete definitions of `enum hpd_pin` and `enum intel_hotplug_state` are expected from display type headers included by users of this header.

## Integration Points
Included by platform IRQ code, connector/encoder setup code, and display lifecycle code. It also forms the contract between hotplug IRQ decoding and the generic worker/storm layer in `intel_hotplug.c`.

## Risks
Because this header uses forward declarations and externally defined enums, include order must already provide `enum hpd_pin` and `enum intel_hotplug_state` where prototypes are parsed. Misusing block/unblock APIs can leak blocked HPD state or drop queued hotplug events.

## Test and Build Signals
Build coverage should include all users of this header, especially non-I915 stubs in adjacent display headers and configs where hotplug support is compiled without unrelated optional display features.
