# Research: sources/linux/include/drm/intel/intel_lb_mei_interface.h

## Purpose
Defines the MEI component interface for Intel late-binding payload delivery to authentication firmware.

## Important APIs/Data Structures
`INTEL_LB_FLAG_IS_PERSISTENT` marks payloads that should survive warm reset. `enum intel_lb_type` currently identifies fan-control and Ocode payloads. `enum intel_lb_status` defines firmware status/error codes. `struct intel_lb_component_ops` exposes `push_payload()`.

## Control Flow
A caller selects a payload type, optional flags, and buffer, then invokes `push_payload`; the provider returns zero, negative errno for transport failure, or a positive firmware status code.

## Dependencies
Depends on Linux bit and type helpers plus a forward-declared `struct device`.

## Integration Points
Integrates a graphics driver or management path with a MEI-backed authentication firmware service for late-bound firmware/configuration payloads.

## Risks
Status values are a firmware contract. Persistent writes affect flash state, so type, size, flags, signatures, and payload verification errors must be surfaced accurately.

## Test/Build Signals
Build signals are provider callback compatibility. Runtime signals include successful MEI component binding and precise handling of firmware statuses such as invalid signature, timeout, buffer too small, or command errors.
