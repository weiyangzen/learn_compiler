# Research: sources/linux/drivers/usb/typec/ucsi/thunderbolt.c

## Purpose
This file implements Thunderbolt alternate-mode support for UCSI. It maps Type-C Thunderbolt altmode enter, exit, and VDM callbacks to UCSI `SET_NEW_CAM` commands and synthesized VDM ACK responses.

## Important APIs and Data Structures
`struct ucsi_tbt` stores the owning connector, Type-C altmode, work item, CAM offset, and pending VDM header. The main helper `ucsi_thunderbolt_set_altmode()` builds a `UCSI_SET_NEW_CAM` command with connector number, CAM index, enter flag, and optional VDO payload.

Public integration functions are `ucsi_register_thunderbolt()` and `ucsi_thunderbolt_remove_partner()`. Type-C altmode callbacks are provided through `ucsi_thunderbolt_ops`.

## Control Flow
Registration creates a port altmode. If firmware supports alternate-mode override, it allocates private data, initializes work, and installs Type-C operations. Enter checks current CAM and refuses if another mode is active; otherwise it sends `SET_NEW_CAM`, schedules an ACKed Enter Mode VDM, and updates active altmode state. Exit sends `SET_NEW_CAM` with enter cleared and schedules an ACKed Exit Mode VDM. Incoming initiator VDMs are ACKed asynchronously, with SVDM version downgraded if the partner used an older version.

## Dependencies
The file depends on Type-C Thunderbolt definitions, PD VDO helpers, Type-C altmode APIs, workqueues, and UCSI command helpers. It is built only when `CONFIG_TYPEC_TBT_ALTMODE` is available; otherwise `ucsi.h` provides stub registration and cleanup.

## Integration Points
`ucsi.c` invokes this file when a connector altmode has Thunderbolt SVID. Partner cleanup calls `ucsi_thunderbolt_remove_partner()` to cancel pending work. The UCSI command path uses the shared core locking and command/ACK handling through `ucsi_send_command()`.

## Risks
The file only installs active operations when override is supported; without override, it registers the altmode but leaves firmware-controlled behavior. CAM index and active-state handling must agree with UCSI core and vendor-specific remapping. Work items must be cancelled before partner teardown to avoid VDM callbacks against removed devices.

## Test and Build Signals
Build requires Type-C TBT altmode support. Runtime signals include Thunderbolt altmode registration, successful enter and exit commands on override-capable firmware, correct active altmode state after entry, and absence of pending-work warnings during partner disconnect or driver removal.
