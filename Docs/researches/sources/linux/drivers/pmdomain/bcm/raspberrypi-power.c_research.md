# Research: sources/linux/drivers/pmdomain/bcm/raspberrypi-power.c

## Purpose
`raspberrypi-power.c` exposes Raspberry Pi firmware-controlled power domains as generic PM domains, supporting both the newer domain-state mailbox interface and legacy power-state tags for selected domains.

## Important APIs/Data Structures
`struct rpi_power_domains` stores firmware handle, interface support flag, onecell data, and fixed domain array. `struct rpi_power_domain` wraps a `generic_pm_domain`, firmware domain ID, old-interface flag, and firmware handle. `struct rpi_power_domain_packet` is the mailbox payload for get/set operations.

## Control Flow
Probe allocates provider state, resolves the `firmware` phandle, obtains the firmware handle, detects new-domain support by issuing `GET_DOMAIN_STATE` with a sentinel state, initializes domains supported by the new interface, always initializes USB through the old interface, and registers an OF onecell provider. Power on/off creates a packet and calls either `RPI_FIRMWARE_SET_DOMAIN_STATE` or legacy `RPI_FIRMWARE_SET_POWER_STATE`.

## Dependencies
The driver depends on Raspberry Pi firmware APIs, OF phandles, generic PM-domain APIs, dt-binding domain IDs, platform driver registration, and built-in firmware support enforced by Kconfig.

## Integration Points
Device-tree compatible `raspberrypi,bcm2835-power` binds the provider. Consumers reference indexes from `dt-bindings/power/raspberrypi-power.h`. USB uses the legacy firmware interface to support older firmware.

## Risks
Firmware silently ignores unknown tags, so interface detection relies on a sentinel return value. Domains unsupported by old firmware remain NULL in the onecell array except USB. All domains are initialized as off for Linux reference counting even if firmware has them on. `of_genpd_add_provider_onecell()` return is not checked.

## Test/Build Signals
Build with `CONFIG_RASPBERRYPI_POWER=y` and built-in firmware support. Runtime validation should cover new-interface detection, USB legacy power control, NULL domains on old firmware, on/off mailbox errors, onecell index mapping, and provider registration through the firmware phandle.
