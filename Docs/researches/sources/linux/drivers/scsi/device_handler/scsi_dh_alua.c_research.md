# Research: sources/linux/drivers/scsi/device_handler/scsi_dh_alua.c

## Purpose
`scsi_dh_alua.c` implements the generic SPC-3 ALUA SCSI device handler for DM multipath. It discovers target port group support, tracks shared ALUA port-group state, issues REPORT TARGET PORT GROUPS and SET TARGET PORT GROUPS commands, blocks I/O to unusable paths, and reacts to sense codes that indicate ALUA transitions.

## Important APIs/Data Structures
- `struct alua_port_group` is shared by paths with the same device identifier and target port group ID. It contains a kref, RCU list membership, ALUA state/preferred/valid-state fields, transition timeout, delayed RTPG work, queue list, and selected `rtpg_sdev`.
- `struct alua_dh_data` is per SCSI device handler state: RCU pointer to the port group, group ID, init lock, SCSI device pointer, disabled flag, and attach initialization status.
- `struct alua_queue_data` carries activation callbacks for asynchronous completion.
- `alua_dh` registers `attach`, `detach`, `prep_fn`, `check_sense`, `activate`, `rescan`, and `set_params` callbacks with the SCSI device-handler core.
- `submit_rtpg()` and `submit_stpg()` build MAINTENANCE IN/OUT CDBs and call `scsi_execute_cmd()`.

## Control Flow
Attach starts in `alua_bus_attach()`, which allocates `alua_dh_data`, initializes locks, and calls `alua_initialize()`. Initialization checks whether the device is a disk and supports TPGS, extracts target port-group descriptors from VPD, allocates or shares an `alua_port_group`, links the device into the group's `dh_list`, and queues an initial RTPG.

Activation enters `alua_activate()`. It allocates callback data, takes a reference on the port group, and queues work through `alua_rtpg_queue()` with STPG requested. `alua_rtpg_work()` serializes RTPG/STPG operations per port group, retries while state is transitioning, can switch to another path for RTPG if the current path is temporarily unavailable, invokes callbacks, and releases SCSI device and kref references.

`alua_rtpg()` issues REPORT TARGET GROUP STATES, retries without extended headers for arrays that reject them, parses returned descriptors, updates every known matching port group and each path's `sdev->access_state`, and returns SCSI_DH status based on the resulting state. `alua_stpg()` sends SET TARGET PORT GROUPS when explicit TPGS is supported and a switch to active/optimized is needed. `alua_prep_fn()` fails requests on standby, unavailable, and offline states; `alua_check_sense()` schedules rechecks or retries on ALUA-related sense codes.

## Dependencies
The handler depends on SCSI command execution, sense parsing, VPD helpers, SCSI device handler registration, RCU, krefs, spinlocks, mutexes, delayed workqueues, and block request status flags. It uses ALUA constants from SCSI protocol headers and kernel workqueue infrastructure.

## Integration Points
- Registers as handler name `"alua"` through `scsi_register_device_handler()`.
- DM multipath can select it through `hardware_handler` settings and pass `set_params` such as the optimize STPG flag.
- Updates `sdev->access_state` for path priority/availability consumers.
- Uses `check_sense` to influence SCSI error disposition and retry behavior.
- Creates `kaluad` workqueue for asynchronous path evaluation and failover.

## Risks
- Port groups are shared through global lists, RCU, spinlocks, and krefs; reference or lock mistakes can create use-after-free or stuck work.
- The worker has complex retry and transition timeout behavior, so incorrect state flags can cause repeated failover attempts or path suppression.
- Array-specific deviations are handled by fallback logic; new hardware quirks may need more exceptions.
- `prep_fn` allows transitioning paths but rejects other states, so stale state can incorrectly fail or allow I/O.
- The code depends on correct VPD descriptors; devices with missing or malformed page 0x83 data are unsupported.

## Test/Build Signals
- Build requires `CONFIG_SCSI_DH_ALUA` and the SCSI device-handler core.
- Runtime attach should log TPGS support and port group/relative port data.
- Tests should cover implicit-only, explicit-only, mixed TPGS, unsupported non-disk devices, RTPG extended-header fallback, transition retries, STPG activation, detach during queued work, and sense-driven rechecks.
