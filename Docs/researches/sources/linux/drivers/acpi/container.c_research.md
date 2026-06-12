# Research: sources/linux/drivers/acpi/container.c

## Purpose
Hooks ACPI generic container devices into the Linux container subsystem or, when full container support is disabled, registers them as hotpluggable ACPI scan targets.

## Important APIs/Data Structures
- `container_device_ids[]`: matches generic container and bridge-like IDs (`ACPI0004`, `PNP0A05`, `PNP0A06`).
- `check_offline()`: child-walk helper that verifies all dependent devices can be offlined.
- `acpi_container_offline()`: container subsystem callback used before offlining a container device.
- `container_device_attach()`, `container_device_detach()`, `container_device_online()`: attach/detach/online hooks used by the ACPI scan handler.
- `container_handler`: `struct acpi_scan_handler` that declares IDs and hotplug behavior.

## Control Flow
With `CONFIG_ACPI_CONTAINER`, `acpi_container_init()` registers `container_handler` with the ACPI scan core. When a matching ACPI object appears, `container_device_attach()` skips dock stations, allocates a `container_dev`, associates the ACPI companion, sets the offline callback, and registers the device on `container_subsys`. The attached container device is stashed in `adev->driver_data`.

When the ACPI core needs to offline the container, `acpi_container_offline()` walks direct ACPI children and calls `acpi_scan_is_offline()` to ensure their physical companions are safe to offline. Hotplug online notifications call `container_device_online()`, which emits `KOBJ_ONLINE` on the registered container device.

Detach clears `adev->driver_data` and unregisters the container device. Without `CONFIG_ACPI_CONTAINER`, the file still registers the IDs with ACPI scan and marks them hotpluggable by name, but it does not create `container_subsys` devices.

## Dependencies
- ACPI scan core and `struct acpi_scan_handler`.
- Linux container subsystem via `<linux/container.h>`.
- ACPI child iteration helper `acpi_dev_for_each_child()`.
- ACPI hotplug state helpers from `internal.h`.

## Integration Points
- Extends ACPI namespace scanning for container-class devices.
- Bridges ACPI containers into the generic Linux container bus when enabled.
- Cooperates with dock handling by explicitly skipping objects flagged as dock stations.
- Relies on hotplug callbacks (`demand_offline`, `notify_online`) from the ACPI scan framework.

## Risks
- Offline decisions depend on the correctness of `acpi_scan_is_offline()` for each child companion; any false positive could permit unsafe offlining.
- The attach path stores the container device in `adev->driver_data`, so other code must not assume that field is free for a separate consumer.
- The non-container fallback still changes scan/hotplug behavior even though no `container_subsys` device is created, so config changes alter integration semantics noticeably.

## Test/Build Signals
- Build behavior differs materially with `CONFIG_ACPI_CONTAINER`.
- Successful attachment is visible as a registered device on `container_subsys` with the ACPI device name.
- Hotplug tests should exercise attach, detach, and online notification paths, plus offline refusal when any child cannot be quiesced.
