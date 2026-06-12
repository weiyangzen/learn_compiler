# Research: sources/linux/drivers/net/ipa/ipa_qmi.h

## Purpose
`ipa_qmi.h` defines the QMI state embedded in `struct ipa` and declares setup/teardown APIs for the AP/modem IPA initialization handshake.

## Important APIs/Data Structures
`struct ipa_qmi` stores AP client and server `qmi_handle`s, modem QRTR socket address, the INIT_DRIVER worker, and readiness flags: `initial_boot`, `uc_ready`, `modem_ready`, `indication_requested`, and `indication_sent`. Public functions are `ipa_qmi_setup()` and `ipa_qmi_teardown()`.

## Control Flow
The documented handshake starts when the modem service appears. AP sends INIT_DRIVER, modem sends DRIVER_INIT_COMPLETE when the microcontroller is ready, modem may send INDICATION_REGISTER, and AP may send INIT_COMPLETE. Initial boot requires all pieces; subsequent boots primarily require modem and UC readiness.

## Dependencies
The header includes Linux types, workqueue support, and Qualcomm QMI definitions. It forward-declares `struct ipa`. The implementation depends on QRTR, memory, endpoint, modem, and message-definition files.

## Integration Points
`struct ipa_qmi` is embedded in the core IPA object. `ipa_main.c` calls setup after hardware setup and teardown before endpoint/GSI teardown. `ipa_modem.c` is started after QMI readiness.

## Risks
Readiness flags are stateful across modem reboots; callers must teardown or reset only through the implementation. Workqueue cancellation in teardown is required before releasing QMI handles.

## Test/Build Signals
Compile signals validate QMI type availability. Runtime signals include successful service registration/lookup, INIT_DRIVER transaction completion, and modem netdev startup.
