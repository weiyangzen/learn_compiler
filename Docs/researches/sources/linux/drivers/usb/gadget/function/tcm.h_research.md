# Research: sources/linux/drivers/usb/gadget/function/tcm.h

## Purpose
`tcm.h` declares the USB target-function data structures used by the TCM/UAS and BOT gadget implementation. It connects USB composite function state with the Linux target-core fabric model and represents command, stream, endpoint, and target portal objects.

## Important APIs/data structures
`struct tcm_usbg_nexus` links to a target-core session. `struct usbg_tpg` represents a target portal group with mutex, workqueue, target-core portal group, connection state, nexus, port count, and function instance. `struct usbg_tport` stores the target port WWPN/name and target-core WWN. `struct usbg_cmd` carries a SCSI CDB, target `se_cmd`, USB request, data buffer, flags, UAS tag/state/sense/response fields, and BOT CSW metadata. `struct f_uas` embeds `usb_function`, endpoint pointers, command slots, UAS stream hash, BOT status, and mode flags.

## Control flow
There is no executable logic in this header, but the structure layout describes the implementation flow. USB requests populate `usbg_cmd`, commands are queued through work items into target core, UAS state moves through data send/receive, status, and command queue phases, while BOT mode uses command/status wrappers and BOT-specific pending/wedged flags.

## Dependencies
The header depends on krefs, hash tables, USB composite, USB Attached SCSI, USB mass-storage wrapper definitions, and target-core base/fabric APIs. It also assumes endpoint and request handling from the composite gadget framework.

## Integration points
This file is the shared contract for the USB target mass-storage function implementation, likely `f_tcm.c` and related configfs target-fabric code. It bridges USB UAS/BOT transport state to target-core sessions, portal groups, and SCSI command execution.

## Risks
The command object mixes common, UAS-specific, and BOT-specific state, so lifetime and mode flags must be managed carefully. UAS stream count is tied to SuperSpeed companion stream settings. Hash-table and kref use imply concurrency-sensitive request completion and command teardown paths. Target-core sessions must outlive commands referencing their portal/nexus state.

## Test/build signals
Build signals are successful compilation with USB gadget, UAS/storage, and target-core support enabled. Runtime signals are correct alternate-interface selection between BBB/BOT and UAS, stable command reference cleanup, UAS stream allocation and lookup, BOT command/status wrapper handling, and target-core session/portal registration.
