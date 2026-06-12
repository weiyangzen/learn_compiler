# Research: sources/linux/drivers/media/pci/intel/ivsc/mei_ace.c

## Purpose
This file implements the IVSC ACE MEI client driver. ACE switches camera sensor ownership between IVSC firmware and the host CPU and retrieves the ACE firmware ID needed for ownership commands.

## Important APIs/Data Structures
Important structures are `struct ace_cmd_hdr`, `union ace_cmd_param`, `struct ace_cmd`, `union ace_notif_hdr`, `union ace_notif_cont`, `struct ace_notif`, and `struct mei_ace`. Commands include `ACE_GET_FW_ID`, `ACE_SWITCH_CAMERA_TO_HOST`, and `ACE_SWITCH_CAMERA_TO_IVSC`. The driver binds to `MEI_ACE_UUID`.

## Control Flow
Probe allocates state, enables the MEI client, registers `mei_ace_rx()`, sends `ACE_GET_FW_ID`, enables runtime PM, creates a device link to the CSI MEI device, and schedules post-probe work. Command sending serializes with `ace->lock`, sends a command, waits for an ack completion, validates status and command ID, then optionally waits for a response completion. RX dispatch distinguishes ack notifications, command responses, and firmware-ready events. Post-probe work switches the camera to host and clears ACPI dependencies.

## Dependencies
The file depends on MEI client bus APIs, completions, mutexes, workqueues, runtime PM, ACPI companion handling, UUIDs, and the CSI MEI UUID for device-link discovery.

## Integration Points
It links to the IVSC CSI device for PM ordering. Runtime suspend switches the camera back to IVSC, and runtime resume switches it to host. Removal cancels work, deletes the device link, disables PM, returns ownership to IVSC, and disables the MEI client.

## Risks
Only one outstanding command is supported; any new path must keep the mutex/completion protocol intact. Probe can defer until the CSI MEI child has a fwnode. If ownership switching fails during post-probe or PM transitions, the camera path may remain unavailable to the host.

## Test/Build Signals
Build signals include `module_mei_cl_driver()` registration and MEI device table export. Runtime signals include successful firmware ID retrieval, host ownership switch, device link to CSI, and command ack/response completions within the five-second timeout.
