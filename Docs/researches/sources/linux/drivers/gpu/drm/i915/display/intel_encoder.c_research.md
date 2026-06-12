# Research: sources/linux/drivers/gpu/drm/i915/display/intel_encoder.c

## Purpose
`intel_encoder.c` provides generic encoder lifecycle helpers: delayed link checking, HPD block/unblock operations, suspend/shutdown fan-out, and digital-port allocation defaults.

## Important APIs/data structures
Exports include `intel_encoder_link_check_init()`, `intel_encoder_link_check_queue_work()`, `intel_encoder_link_check_flush_work()`, `intel_encoder_block_all_hpds()`, `intel_encoder_unblock_all_hpds()`, `intel_encoder_suspend_all()`, `intel_encoder_shutdown_all()`, and `intel_dig_port_alloc()`. It operates on `struct intel_encoder`, `struct intel_digital_port`, and display workqueues.

## Control flow
Link-check initialization wires a delayed work item to call `encoder->link_check()`. Queue and flush helpers schedule or cancel this work on the unordered display workqueue. Suspend and shutdown iterate all encoders under modeset locks for the first callback phase, then run completion callbacks after unlocking. HPD helpers iterate encoders and call hotplug block/unblock helpers. Digital port allocation zeroes the object and initializes invalid register sentinels, AUX channel, max lane count, and HDCP mutex.

## Dependencies
The file depends on Linux workqueues, display core/types, `intel_encoder.h`, and hotplug helpers.

## Integration points
All concrete encoder implementations can share delayed link checks and suspend/shutdown dispatch. `intel_dig_port_alloc()` seeds common defaults for HDMI/DP digital encoders.

## Risks
The link-check callback pointer must be initialized before queued work runs. Suspend/shutdown still hold global modeset locks for first-phase callbacks, and the TODO notes this may be unnecessary for some encoders. Missing `HAS_DISPLAY()` guards would affect display-less devices, but these helpers include them.

## Test/build signals
Runtime signals include delayed link work firing and flushing cleanly, no workqueue use-after-free on encoder teardown, HPD blocking during sensitive phases, and suspend/shutdown callbacks executing in expected order.
