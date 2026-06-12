# Research: sources/linux/drivers/gpu/drm/i915/display/intel_hotplug.c

## Purpose
Implements the platform-independent hotplug handling layer for i915 display. It turns decoded HPD pin interrupts into DisplayPort pulse handling, connector detection, userspace hotplug events, polling fallback during HPD storms, and lifecycle management for the related work items.

## Important APIs and Data Structures
Public entry points are `intel_hpd_pin_default()`, `intel_encoder_hotplug()`, `intel_hpd_irq_handler()`, `intel_hpd_trigger_irq()`, `intel_hpd_init()`, `intel_hpd_init_early()`, `intel_hpd_cancel_work()`, `intel_hpd_poll_enable()`, `intel_hpd_poll_disable()`, `intel_hpd_poll_fini()`, `intel_hpd_block()`, `intel_hpd_unblock()`, `intel_hpd_clear_and_unblock()`, `intel_hpd_enable_detection_work()`, `intel_hpd_disable_detection_work()`, `intel_hpd_schedule_detection()`, and `intel_hpd_debugfs_register()`. The central state is `display->hotplug`, including per-pin `stats`, `event_bits`, `retry_bits`, `long_hpd_pin_mask`, `short_hpd_pin_mask`, `poll_enabled`, `detection_work_enabled`, and several work structs.

## Control Flow
`intel_hpd_irq_handler()` is called after platform IRQ code has decoded pin and long-pulse masks. It classifies DP-capable pins, records long/short pulse masks, queues `dig_port_work` for DP pulse handlers, queues `hotplug_work` for connector detection, and invokes storm detection. `i915_digport_work_func()` runs `dig_port->hpd_pulse()` and falls back to regular hotplug if the pulse handler returns `IRQ_NONE`. `i915_hotplug_work_func()` probes affected connectors, emits single-connector or global hotplug events, and schedules retries for connectors returning `INTEL_HOTPLUG_RETRY`.

## Dependencies
Depends on DRM connector probing and hotplug helpers, i915 display power/runtime PM helpers, DP pulse handling hooks, HDCP cancellation helpers, connector iteration helpers, debugfs, workqueues, spinlocks, and `intel_hpd_irq_setup()` from `intel_hotplug_irq.c`.

## Integration Points
This file receives hardware-independent HPD pin masks from `intel_hotplug_irq.c`. It calls encoder `hotplug()` methods and digital port `hpd_pulse()` hooks owned by encoder setup code. Userspace is notified through `drm_kms_helper_connector_hotplug_event()` or `drm_kms_helper_hotplug_event()`. Debugfs exposes HPD storm threshold, short-storm detection, and long-HPD ignore control.

## Risks
HPD state is shared between hard IRQ context, delayed work, connector probing, polling, and runtime PM paths, so lock ordering around `display->irq.lock` and `mode_config.mutex` is critical. Storm mitigation temporarily changes connector polling mode and disables HPD pins, so missed reenable or blocked-pin accounting bugs can leave connectors undetected. The source contains a duplicated `connector->hotplug_retries = 0;` line in the hotplug work path, which is harmless-looking but worth verifying against the intended control flow.

## Test and Build Signals
Useful signals include KMS hotplug tests, DP short-pulse and MST tests, suspend/resume hotplug tests, debugfs threshold writes, lockdep for IRQ/modeset locking, and build coverage with `CONFIG_DEBUG_FS`, DP MST enabled and disabled, and platforms with and without GMCH/PCH split display.
