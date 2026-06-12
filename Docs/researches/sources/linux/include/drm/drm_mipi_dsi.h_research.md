# Research: sources/linux/include/drm/drm_mipi_dsi.h

## Purpose
`drm_mipi_dsi.h` declares the MIPI DSI bus API used by DSI hosts and peripheral drivers. It covers packet construction, host registration, DSI device registration/attachment, generic and DCS transfers, multi-command error accumulation, dual-DSI command helpers, and DSI driver registration.

## Important APIs/Data Structures
- `struct mipi_dsi_msg` describes one transfer with channel, packet type, flags, TX buffer, and RX buffer.
- `struct mipi_dsi_packet` is the protocol packet form with header and payload.
- `struct mipi_dsi_host_ops` supplies host `attach`, `detach`, and `transfer` callbacks.
- `struct mipi_dsi_host` registers a host device and operations.
- `struct mipi_dsi_device_info` and `struct mipi_dsi_device` describe peripherals, channel, lanes, pixel format, mode flags, lane rates, and DSC config.
- `struct mipi_dsi_multi_context` accumulates the first error across a command sequence.
- `struct mipi_dsi_driver` wraps a driver-model `device_driver` with DSI-specific probe/remove/shutdown callbacks.

## Control Flow
Host drivers register a `mipi_dsi_host`. Peripheral devices are created from static info or device tree, then attach to the host. Panel/bridge drivers issue generic or DCS commands, which the core packages into `mipi_dsi_msg`/`mipi_dsi_packet` and dispatches through host `transfer()`. Multi helpers skip later operations after `accum_err` becomes nonzero. Dual helpers send the same command sequence to two DSI devices, stopping the second transfer when the first fails in dedicated dual write helpers.

## Dependencies
The header includes Linux device and delay APIs. It forward-declares DSI host/device, device tree nodes, DSC PPS/config types, module ownership, and uses driver-model bus registration primitives.

## Integration Points
It integrates with the Linux device model through `mipi_dsi_bus_type`, OF lookup, devm registration/attachment, DRM DSC data, panel/bridge drivers, and module registration via `module_mipi_dsi_driver()`.

## Risks
Host `transfer()` callbacks may be invoked regardless of host power state, so host drivers must ensure hardware is enabled if needed. The generic `mipi_dsi_dual()` macro evaluates the function and arguments twice, so side effects in arguments are dangerous. Zero lane-rate limits are accepted only for legacy drivers. Multi-command contexts must be initialized correctly and checked at the end.

## Test/Build Signals
Build needs device model, delay, module, OF, and DRM DSC declarations through include context. Tests should cover packet short/long classification, packet creation, attach/detach state, generic and DCS read/write sizes, multi-context error short-circuiting, dual-DSI sequencing, pixel-format-to-bpp conversion, and driver registration/unregistration.
