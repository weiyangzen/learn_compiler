# Research: sources/linux/drivers/watchdog/exar_wdt.c

## Purpose
This file implements watchdog support for Exar/MaxLinear XR28V38x UART chips that expose a Super I/O watchdog logical device. It discovers active devices on known config ports and registers platform devices for watchdog-core handling.

## Important APIs/data structures
`struct wdt_priv` stores I/O lock, runtime I/O resource, watchdog device, detected device ID, config port, enter key, time unit, and encoded timeout. `struct wdt_pdev_node` tracks dynamically registered platform devices. Super I/O helpers enter/exit config mode, select the watchdog logical device, and read/write registers.

## Control flow
Module init scans config ports `0x2e` and `0x4e` with several enter keys. Detection validates vendor/device IDs, selects the watchdog logical device, and reads its runtime base if active. Each detected watchdog is registered as a platform device, then `platform_driver_probe` initializes watchdog core state. Probe configures watchdog control, sets timeout encoding, stops the hardware, and registers the watchdog. Start disarms, selects unit, and writes the timeout twice to arm. Ping reads the value register. Stop writes a two-value disarm sequence.

## Dependencies
The driver depends on I/O-port access, platform device registration, list management, watchdog core, resource definitions, and Super I/O register conventions.

## Integration points
It exposes one watchdog per discovered active runtime base. `watchdog_stop_on_reboot` and `watchdog_stop_on_unregister` integrate shutdown policy. Long timeouts switch from seconds to minutes.

## Risks
Super I/O probing can conflict with other drivers if locking is wrong, though `request_muxed_region` mitigates this. Only known device IDs are supported. Timeout values above 255 seconds are rounded up to minutes, reducing precision.

## Test/build signals
Build requires platform and I/O-port support. Runtime testing should cover multi-device discovery, each enter key path, runtime base inactive devices, timeout unit switch, start/ping/stop sequences, and unregister cleanup.
