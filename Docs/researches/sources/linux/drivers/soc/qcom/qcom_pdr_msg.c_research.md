# Research: sources/linux/drivers/soc/qcom/qcom_pdr_msg.c

## Purpose
`qcom_pdr_msg.c` is a data-only QMI descriptor module for Qualcomm Protection Domain Restart and SERVREG messages. It describes how C structures from `pdr_internal.h` are encoded to and decoded from QMI TLV wire format, and exports those descriptor arrays for users such as the PD mapper and PDR clients.

## Important APIs/Data Structures
The file defines many `const struct qmi_elem_info` arrays. Important descriptors include `servreg_get_domain_list_req_ei`, `servreg_get_domain_list_resp_ei`, listener registration request/response descriptors, restart-PD request/response descriptors, state-updated indications, acknowledgement request/response descriptors, and local PFR request/response descriptors. `servreg_location_entry_ei` is a nested descriptor used by domain-list responses.

Each element records QMI data type, element length/size, array behavior, TLV type, offset into the target C structure, and nested `ei_array` where needed. Common response fields reference `qmi_response_type_v01_ei` from the QMI encoder module.

## Control Flow
There is no executable control flow beyond module load. The arrays are consumed by QMI encode/decode functions. For example, `qcom_pd_mapper.c` passes `servreg_get_domain_list_req_ei` to decode inbound domain-list requests and `servreg_get_domain_list_resp_ei` to encode responses. Optional fields are represented by a `QMI_OPT_FLAG` entry followed by the field sharing the same TLV type. Variable-length arrays use a `QMI_DATA_LEN` descriptor followed by a `QMI_STRUCT` or `QMI_STRING` descriptor.

## Dependencies
The descriptors depend on `linux/soc/qcom/qmi.h` for QMI element metadata and common QMI response declarations, and on `pdr_internal.h` for SERVREG structure definitions, constants, message IDs, and maximum lengths. Within the listed set, they are interpreted by `qmi_encdec.c` and used by `qcom_pd_mapper.c`.

## Integration Points
All descriptor arrays are exported with `EXPORT_SYMBOL_GPL`, making this file the schema provider for kernel QMI PDR/SERVREG clients and servers. Because QMI encoding is descriptor driven, any structure layout change in `pdr_internal.h` must be reflected here through matching offsets and lengths. The descriptors are also the contract between local kernel code and remote Qualcomm firmware services.

## Risks
Descriptor errors are high impact: a wrong offset, TLV type, optional flag pairing, element length, or array type can silently corrupt QMI messages or make remote services reject them. String descriptors must leave room for a terminating NUL in decoded C buffers. Several messages use variable-length arrays, making `QMI_DATA_LEN` pairing and maximum lengths critical. Since this module has no active logic, problems often surface only when another driver sends or receives a specific message.

## Test/Build Signals
The module declares `MODULE_DESCRIPTION("Qualcomm Protection Domain messages data")` and exports all schemas as GPL symbols. Build signals are successful compilation against `pdr_internal.h` and `qmi.h`. Runtime validation is indirect: QMI clients decode SERVREG requests/indications successfully and remote peers accept encoded responses or requests. There are no direct tests or probe callbacks in this file.
