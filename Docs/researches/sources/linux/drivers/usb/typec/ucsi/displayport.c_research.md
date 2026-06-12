# Research: sources/linux/drivers/usb/typec/ucsi/displayport.c

## Purpose
This file implements DisplayPort alternate-mode support for the UCSI core. It wraps UCSI Current Alternate Mode and Set New CAM commands behind Type-C altmode operations and synthesizes DP VDM responses for the Type-C alternate-mode framework.

## Important APIs and Data Structures
`struct ucsi_dp` stores DisplayPort status/config data, the owning UCSI connector, the Type-C altmode, work item, CAM offset, override capability, initialization state, and pending VDM header/data. `UCSI_CMD_SET_NEW_CAM()` builds the UCSI command used to enter or exit a selected alternate mode with a pin assignment.

The file implements `ucsi_displayport_enter()`, `ucsi_displayport_exit()`, `ucsi_displayport_vdm()`, `ucsi_displayport_remove_partner()`, and `ucsi_register_displayport()`. The Type-C operations table is `ucsi_displayport_ops`.

## Control Flow
Registration modifies the advertised DP VDO to claim receptacle and broad pin-assignment support, registers a port altmode, allocates `ucsi_dp`, and attaches Type-C altmode ops. Enter first checks current CAM; if no mode is active, it fabricates an ACKed Enter Mode VDM and schedules work. Configure handles `DP_CMD_CONFIGURE`, stores the requested config, sends `SET_NEW_CAM` if override is supported, ACKs or NAKs, and updates active altmode state after initialization.

Status update is partly guessed because the UCSI path does not expose the DP Status Update VDO directly. It marks DP enabled, infers UFP/DFP connection direction from the DP capability VDO, and prefers multi-function when pin D is available.

## Dependencies
The file depends on Type-C DP definitions, PD VDO helpers, workqueues, and UCSI core command helpers. It is compiled only when `CONFIG_TYPEC_DP_ALTMODE` is available; otherwise `ucsi.h` provides fallback registration.

## Integration Points
`ucsi.c` calls `ucsi_register_displayport()` when registering connector altmodes with DP SVID or NVIDIA VirtualLink DP mode. Partner cleanup calls `ucsi_displayport_remove_partner()` to cancel pending VDM work and reset DP cached state.

## Risks
Alternate-mode override is optional in UCSI. Without it, the file can expose capabilities but must reject user-initiated changes after firmware has initialized the mode. The guessed DP status may not match firmware reality. CAM index validation and active-mode state must remain synchronized with `ucsi.c` and vendor remapping in `ucsi_ccg.c`.

## Test and Build Signals
Build requires Type-C DP altmode support. Runtime signals include DP altmode registration under Type-C sysfs, successful Enter/Exit/Configure VDM handling, correct `SET_NEW_CAM` commands on override-capable firmware, and active-mode updates after CAM changes.
