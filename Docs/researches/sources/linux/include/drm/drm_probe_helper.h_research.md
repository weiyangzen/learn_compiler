# Research: sources/linux/include/drm/drm_probe_helper.h

## Purpose
`drm_probe_helper.h` declares KMS connector probing, hotplug, polling, fixed-mode, and DDC-based detect helpers for DRM drivers.

## Important APIs/Data Structures
The header declares `drm_helper_probe_single_connector_modes()`, `drm_helper_probe_detect()`, poll init/fini/disable/enable/reschedule helpers, HPD event helpers, hotplug event helpers, `drm_kms_helper_is_poll_worker()`, fixed-mode validation and mode retrieval helpers, TV mode retrieval, and `drm_connector_helper_detect_from_ddc()`.

## Control Flow
Drivers initialize polling support, invoke connector probing to populate modes within max dimensions, react to HPD IRQs by calling device or connector event helpers, and use fixed-mode/DDC helpers inside connector callbacks. Polling can be disabled during sensitive operations and re-enabled afterward.

## Dependencies
The header includes `drm_modes.h` and forward-declares connectors, CRTCs, devices, and modeset acquire contexts. It relies on KMS connector helper callbacks in implementation code outside this header.

## Integration Points
These helpers integrate with connector mode lists, HPD IRQ handling, sysfs/user hotplug notifications, polling workers, DDC probing, and fixed-panel mode validation.

## Risks
Improper poll disable/enable sequencing can miss hotplug events or race with connector state. Probe helpers use modeset acquisition contexts, so lock acquisition failures must be propagated. Fixed-mode helpers must reject incompatible modes without hiding valid panel modes.

## Test/Build Signals
Tests should cover single-connector probing, forced detect, HPD IRQ event return values, poll worker detection, fixed-mode validation, DDC detect fallback, and hotplug event emission.
