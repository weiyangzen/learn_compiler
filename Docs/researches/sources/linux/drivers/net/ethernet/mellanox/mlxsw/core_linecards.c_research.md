# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/core_linecards.c

## Purpose
`core_linecards.c` manages modular `mlxsw` linecard lifecycle: discovering slot count, provisioning and unprovisioning INI images, tracking provisioned/ready/active states, dispatching active/inactive events, exposing devlink linecard operations, and supporting linecard firmware flashing.

## Important APIs/Data Structures
- `struct mlxsw_linecards` is the global slot manager with `count`, core/bus pointers, event listener list, and flexible linecard array.
- `struct mlxsw_linecard` state is manipulated here through `slot_index`, `provisioned`, `ready`, `active`, versions, device firmware info, `devlink_linecard`, and locking.
- `struct mlxsw_linecard_types_info` holds parsed linecard INI bundle data and type lookup tables.
- Exported APIs include `mlxsw_linecards_init()`, `mlxsw_linecards_fini()`, `mlxsw_linecards_event_ops_register()`, `mlxsw_linecards_event_ops_unregister()`, `mlxsw_linecard_devlink_info_get()`, and `mlxsw_linecard_flash_update()`.
- Devlink callbacks are grouped in `mlxsw_linecard_ops`.

## Control Flow
Initialization queries `MGPIR` for slot count, loads an optional firmware INI bundle, registers DSDSC and BCTOE event listeners, registers an IRQ event handler, creates devlink linecard objects, enables per-slot event delivery, and processes initial slot status. Provisioning erases the current INI image with `MBCT`, transfers the selected INI in register-sized chunks, schedules a status-event timeout, and activates the image. Status events are copied in atomic context, processed later on a workqueue, and transition state in order: provisioned, ready, active, inactive, not ready, unprovisioned. Unprovisioning removes selected ports, waits for INI not in use, schedules an unprovision timeout, and erases the image. Firmware flashing locks the linecard, requires active state, and passes nested-device firmware operations to `mlxsw_core_fw_flash()`.

## Dependencies
The file depends on workqueues, mutexes, devlink linecards, firmware loading, and the `mlxfw` firmware update framework. It uses many register helpers from `core.h` for `MDDQ`, `MDDT`, `MBCT`, `MDDC`, `MCQI`, `MCC`, `MCDA`, and `MGIR`. It calls `mlxsw_linecard_bdev_add()`/`del()` from `core_linecard_dev.c` and uses core port removal callbacks through `mlxsw_core_ports_remove_selected()`.

## Integration Points
It is the central event publisher for linecard-aware subsystems. `core_hwmon.c`, `core_thermal.c`, and `minimal.c` register `mlxsw_linecards_event_ops` consumers. It integrates with devlink provisioning APIs, nested linecard devlink devices, firmware-class loading for `mellanox/lc_ini_bundle_<minor>_<subminor>.bin`, hardware trap listeners, and core IRQ event handling.

## Risks
Linecard transitions are asynchronous and protected by per-linecard mutexes, so deadlocks or ordering regressions can affect all consumers. Timeout handling calls `mlxsw_linecard_provision_fail()` if expected status events do not arrive. INI bundle parsing mutates copied firmware data by byte-swapping 32-bit words; validation must stay aligned with bundle format. Only the first flashable device on a linecard is exposed, with later ones ignored after a warning. Failure paths need to preserve hardware FSM state by clearing errors when MBCT reports failure.

## Test/Build Signals
Build signals include devlink linecard and mlxfw API compatibility. Runtime signals include `devlink linecard` type listing from the parsed INI bundle, successful provision/unprovision transitions, DSDSC/BCTOE events updating state, active/inactive callbacks reaching subscribers, and linecard firmware flash progress through nested devlink. Missing INI bundle should warn but not fail global linecard initialization.
