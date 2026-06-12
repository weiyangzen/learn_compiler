# Research: sources/linux/drivers/platform/chrome/cros_typec_altmode.c

## Purpose
This file adapts Chrome EC Type-C alternate-mode handling to the Linux Type-C altmode framework. It registers DisplayPort and Thunderbolt altmodes, handles AP-driven mode entry/exit, and asynchronously sends synthetic VDM acknowledgements to the Type-C core when the EC has already performed the policy action.

## Important APIs/Data Structures
`struct cros_typec_altmode_data` is shared state for one altmode: work item, port, altmode pointer, AP-mode-entry support, mutex, pending VDM header/data, SVID, and mode index. `struct cros_typec_dp_data` extends it with DisplayPort status/configuration state. Public functions are `cros_typec_register_displayport`, `cros_typec_register_thunderbolt`, and `cros_typec_displayport_status_update`.

## Control Flow
Registration calls `typec_port_register_altmode`, allocates driver data, initializes work and lock state, installs `cros_typec_altmode_ops`, and stores the data with `typec_altmode_set_drvdata`. Enter and exit operations send `EC_CMD_TYPEC_CONTROL` commands to the EC, then queue a worker that calls `typec_altmode_vdm` with an ACK VDM to update the Type-C altmode state.

VDM callbacks inspect command type, SVDM version, SVID, and command. DisplayPort configure requests are acknowledged immediately after saving the requested config; DisplayPort status updates are held until mux/status code calls `cros_typec_displayport_status_update`, at which point the status VDO is returned. Thunderbolt enter-mode VDMs are intentionally not acknowledged through the Thunderbolt driver because mux configuration is handled by the Chrome EC Type-C driver.

## Dependencies
The file depends on the Chrome EC Type-C data model, `EC_CMD_TYPEC_CONTROL`, workqueues, mutexes, USB Type-C altmode APIs, DP altmode helpers, Thunderbolt altmode helpers, and PD VDO macros.

## Integration Points
`cros_ec_typec` uses these helpers while registering partner/port altmodes. DP mux/status paths call `cros_typec_displayport_status_update` to complete pending DP status requests. The EC remains the hardware policy actor, while Linux Type-C altmode drivers receive framework-visible VDM events.

## Risks
The worker stores pointers to VDO data; correctness relies on the referenced storage living until the worker runs, which is true for embedded DP state but not safe for arbitrary stack data. Work is not explicitly canceled here, so altmode lifetime must be governed by devm/typec teardown ordering. AP-driven entry is feature-gated; unsupported systems return `-EOPNOTSUPP`.

## Test/Build Signals
Build with `CONFIG_TYPEC_DP_ALTMODE` and `CONFIG_TYPEC_TBT_ALTMODE` variants. Test DP enter/exit, DP configure/status sequencing, SVDM version downgrade, Thunderbolt VDM handling, EC command failures, unsupported AP-mode-entry paths, and altmode teardown while work may be pending.
