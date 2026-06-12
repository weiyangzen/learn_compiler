# Research: sources/linux/drivers/net/ipa/ipa_qmi_msg.c

## Purpose
`ipa_qmi_msg.c` provides QMI element descriptors for all IPA QMI messages and nested structures used by the AP/modem handshake. It contains no control logic; it is schema metadata consumed by the Linux QMI encoder/decoder.

## Important APIs/Data Structures
The exported arrays are `ipa_indication_register_req_ei`, `ipa_indication_register_rsp_ei`, `ipa_driver_init_complete_req_ei`, `ipa_driver_init_complete_rsp_ei`, `ipa_init_complete_ind_ei`, `ipa_mem_bounds_ei`, `ipa_mem_array_ei`, `ipa_mem_range_ei`, `ipa_init_modem_driver_req_ei`, and `ipa_init_modem_driver_rsp_ei`.

Each `struct qmi_elem_info` entry describes a TLV field: data type, element length, element size, TLV type, offset into the C structure, and optional nested element array. Optional fields use `QMI_OPT_FLAG` followed by the field value with the same TLV type. Arrays terminate with `QMI_EOTI`.

## Control Flow
At runtime, `ipa_qmi.c` passes these arrays to `qmi_handle_init()`, `qmi_send_request()`, `qmi_send_response()`, and `qmi_send_indication()`. The QMI core walks the arrays to decode incoming modem messages and encode outgoing AP messages.

## Dependencies
The file depends on `offsetof()`, `sizeof_field()`, Qualcomm QMI core element types, `qmi_response_type_v01_ei`, and the C message structs from `ipa_qmi_msg.h`.

## Integration Points
This file is tightly paired with `ipa_qmi_msg.h` and used only by the IPA QMI implementation. Any field added to a message struct must be reflected in these descriptors and size constants.

## Risks
Schema mismatches are high impact: wrong offsets, TLV IDs, optional flags, or max message sizes can make the modem reject messages or decode corrupt data. Because this metadata is static, there is little runtime validation beyond QMI transaction failure.

## Test/Build Signals
Compile-time `sizeof_field()` and `offsetof()` references catch renamed or removed fields. Runtime signals are QMI encode/decode success, successful INIT_DRIVER response, and absence of modem-side handshake failures.
