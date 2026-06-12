# Research: sources/linux/drivers/net/wireless/ath/ath10k/qmi_wlfw_v01.h

## Purpose

`qmi_wlfw_v01.h` is the generated-style WLFW QMI protocol contract for ath10k. It defines service id/version, message ids, maximum array and string sizes, enums, request/response/indication C structures, maximum encoded message lengths, and extern declarations for the QMI element-info arrays implemented in `qmi_wlfw_v01.c`.

## Important APIs/Data Structures

- Service constants: `WLFW_SERVICE_ID_V01` and `WLFW_SERVICE_VERS_V01`.
- Message ids cover indication registration, FW ready, WLAN mode/config, capabilities, BDF download, calibration download/update/report, MSA info/ready, INI, athdiag, voltage, MAC address, host capability, memory request/response, rejuvenation, dynamic feature masks, M3 info, and XO calibration.
- Limits include memory region count, memory segments, calibration count, data chunk size, CE count, timestamp/build-id lengths, GPIO count, shadow register counts, service map count, and MAC address size.
- Enums define driver modes (`QMI_WLFW_OFF_V01`, mission/FTM/EPPING/WALTEST/CCPM), calibration temperature ids, pipe directions, and memory types.
- Shared structs model CE target pipe config, CE service-pipe config, shadow registers, memory regions/config/segments, RF chip/board/SOC info, and firmware version info.
- Each QMI message struct uses `*_valid` booleans and `*_len` fields for optional TLVs and variable arrays.
- Each message has a `WLFW_*_MAX_MSG_LEN` constant and an extern `qmi_elem_info` schema pointer used by Linux QMI encode/decode.

## Control Flow

The header has no executable control flow. Its structures drive runtime QMI encode/decode: callers populate request structs, pass the matching message id, max length, and `qmi_elem_info` array to `qmi_send_request()`, and receive decoded response or indication structs through the same schemas.

## Dependencies

The file includes `<linux/soc/qcom/qmi.h>` for `struct qmi_response_type_v01`, `struct qmi_elem_info`, and QMI data-type conventions. It depends on exact field names and types matching the element-info arrays in `qmi_wlfw_v01.c` and the firmware WLFW v01 service ABI.

## Integration Points

`qmi.c` uses this header for all WLFW QMI request, response, and indication types. The generated element-info arrays declared here are the bridge between C structs and QRTR/QMI wire TLVs. The CE and shadow-register structs also integrate with `qmi.h` WLAN-enable configuration and SNOC firmware bring-up.

## Risks

This is a protocol ABI file. Changing message ids, max lengths, enum values, optional-valid flags, array limits, or struct field ordering without regenerating the matching `qmi_elem_info` arrays and firmware support would corrupt QMI messages. Some compatibility is explicit, such as the separate `wlfw_host_cap_8bit_req_msg_v01_ei` schema for a host-capability quirk.

## Test/Build Signals

Build signals include all extern `qmi_elem_info` arrays resolving and `qmi.c` compiling with expected field names. Runtime signals include successful encoding/decoding of WLFW requests and indications, especially capability responses, BDF download chunks, MSA info/ready, WLAN config/mode, and FW-ready/MSA-ready indications. Protocol regressions usually appear as QMI rejected requests, decode failures, or firmware service disconnects during bring-up.
