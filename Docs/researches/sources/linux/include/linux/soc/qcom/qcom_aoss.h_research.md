# Research: sources/linux/include/linux/soc/qcom/qcom_aoss.h

## Purpose
Declares the Qualcomm AOSS QMP interface used to send formatted messages to the Always-On Subsystem.

## Important APIs/Data Structures
Opaque `struct qmp` is acquired with `qmp_get()` and released with `qmp_put()`. `qmp_send()` sends a formatted string command. Disabled builds return `ERR_PTR(-ENODEV)` or `-ENODEV`.

## Control Flow
A client gets a QMP handle for its device, sends formatted AOSS messages, and puts the handle during teardown.

## Dependencies
Depends on device/err pointer helpers and `CONFIG_QCOM_AOSS_QMP`.

## Integration Points
Power, clock, thermal, and system-control clients use QMP to communicate low-power or resource requests to AOSS firmware.

## Risks
The format string becomes a firmware command; malformed strings can be ignored or produce unexpected firmware behavior. Handles must be reference-counted correctly.

## Test/Build Signals
Build signals include AOSS QMP enabled/disabled builds. Runtime signals include `qmp_get()` success, command acknowledgements or state changes, and clean `qmp_put()`.
