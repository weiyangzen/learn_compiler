# Research: sources/linux/include/scsi/scsi_dh.h

## Purpose
`scsi_dh.h` defines the SCSI device-handler infrastructure, used primarily by multipath and transport-specific storage arrays to attach handler logic, interpret sense data, activate paths, and prepare requests.

## Important APIs/Data Structures
- SCSI DH result codes distinguish device failures, transport failures, retry classes, timeouts, unsupported handlers, and resource errors.
- `activate_complete` is the asynchronous activation callback type.
- `struct scsi_device_handler` registers a named handler with callbacks for sense checking, attach/detach, activation, request preparation, parameter setting, and rescan.
- Public APIs include `scsi_dh_activate()`, `scsi_dh_attach()`, `scsi_dh_attached_handler_name()`, and `scsi_dh_set_params()`, with no-op or `NOSYS` stubs when `CONFIG_SCSI_DH` is disabled.

## Control Flow
A handler is attached to a request queue/device, may prepare requests before dispatch, and can be activated asynchronously. Sense data from failed commands can be routed through `check_sense()` to produce SCSI disposition decisions. Rescan and parameter callbacks let the handler adjust path state or array-specific behavior.

## Dependencies
The header includes `scsi_device.h` and uses block request queues, SCSI sense headers, modules, and list heads through included definitions.

## Integration Points
Device handlers integrate with SCSI devices, request queues, multipath path activation, and EH sense interpretation. `struct scsi_device` contains `handler` and `handler_data` fields for this infrastructure.

## Risks
The disabled-config stubs return success for activation but no real handler behavior, so callers must tolerate missing handler support. Sense-to-disposition mapping is array-specific and errors can cause wrong retry/failover behavior. Activation callbacks must handle asynchronous completion safely.

## Test/Build Signals
Build signals should cover `CONFIG_SCSI_DH` enabled and disabled. Runtime signals include handler attach, parameter setting, activation callback completion, request preparation, sense classification, and multipath failover behavior.
