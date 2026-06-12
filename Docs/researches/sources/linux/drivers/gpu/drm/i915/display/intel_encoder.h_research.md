# Research: sources/linux/drivers/gpu/drm/i915/display/intel_encoder.h

## Purpose
`intel_encoder.h` declares generic encoder utility functions shared by i915 display encoder implementations.

## Important APIs/data structures
The header forward-declares `struct intel_digital_port`, `struct intel_display`, and `struct intel_encoder`. It declares link-check work helpers, suspend/shutdown fan-out helpers, HPD block/unblock helpers, and `intel_dig_port_alloc()`.

## Control flow
Encoder implementations call link-check init during setup, queue delayed checks after events, and flush during teardown. Display power-management paths call suspend or shutdown helpers across all encoders. Hotplug-sensitive code calls block/unblock around critical sections.

## Dependencies
The header is dependency-light and includes no other headers.

## Integration points
It is a common API layer between concrete encoders such as DP/HDMI/DSI/DVO and shared display lifecycle code.

## Risks
Because the header exposes only prototypes, correct workqueue and callback lifetime handling is enforced by implementation and caller discipline, not by the type system.

## Test/build signals
Build coverage catches declaration/definition mismatch. Runtime confidence comes from clean link-check scheduling, suspend/shutdown fan-out, and stable HPD behavior.
