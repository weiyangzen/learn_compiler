# Research: sources/linux/include/drm/intel/i915_gsc_proxy_mei_interface.h

## Purpose
Defines the component interface between i915 and MEI for Graphics Security Controller proxy traffic, where messages are forwarded between GSC firmware and Management Engine firmware.

## Important APIs/Data Structures
`struct i915_gsc_proxy_component_ops` contains module ownership plus `send()` and `recv()` callbacks. `struct i915_gsc_proxy_component` stores the MEI device and ops pointer.

## Control Flow
The i915 side obtains a component, then sends proxy payloads to ME firmware or receives proxy payloads for GSC firmware through the callback table. Return values are byte counts or negative errno values.

## Dependencies
Depends on Linux types and forward declarations for `struct device` and `struct module`.

## Integration Points
Integrates i915 GSC support with the MEI bus driver implementing the transport. It is a narrow service interface and does not define the message payload format itself.

## Risks
The ops pointer and MEI device lifetime must be synchronized by the component framework. Short transfers, negative errors, or stale device pointers can break firmware handshakes.

## Test/Build Signals
Build signals are callback prototype consistency. Runtime signals include successful component binding and send/receive byte counts matching expected proxy message lengths.
