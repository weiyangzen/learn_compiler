# Research: sources/linux/include/linux/raspberrypi/vchiq_bus.h

## Purpose
This header defines the VCHIQ bus abstraction used to register VCHIQ child devices and match VCHIQ client drivers.

## Important APIs/data structures
`struct vchiq_device` embeds a `struct device` and points to `vchiq_drv_mgmt`. `struct vchiq_driver` provides probe, remove, resume, suspend, an ID table, and embedded `device_driver`. `to_vchiq_device()` and `to_vchiq_driver()` are container helpers. The header declares `vchiq_bus_type`, device register/unregister functions, driver register/unregister functions, and `module_vchiq_driver()`.

## Control flow
Platform VCHIQ code registers child devices on `vchiq_bus_type`. Client modules register a `vchiq_driver`; the driver core matches IDs, calls `probe()`, later invokes PM callbacks, and calls `remove()` before unregister.

## Dependencies
It includes device core and module device-table headers. It forward-declares `vchiq_drv_mgmt` and uses `pm_message_t` through driver-core types.

## Integration points
The bus layer connects VCHIQ transport management to individual service/client drivers. The module helper integrates with normal module init/exit registration patterns.

## Risks
Drivers must embed `struct vchiq_driver` correctly or `container_of()` helpers will misbehave. Device lifetime must be coordinated with VCHIQ management state so child drivers do not dereference stale `drv_mgmt`.

## Test/build signals
Signals include driver registration through `module_vchiq_driver()`, device registration from the parent VCHIQ platform device, successful probe/remove matching, and suspend/resume callback coverage.
