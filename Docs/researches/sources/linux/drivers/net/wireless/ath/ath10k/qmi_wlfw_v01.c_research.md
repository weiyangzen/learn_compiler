# Research: sources/linux/drivers/net/wireless/ath/ath10k/qmi_wlfw_v01.c

## Purpose

`qmi_wlfw_v01.c` implements the QMI element-info tables declared by `qmi_wlfw_v01.h`. These tables describe how each WLFW v01 C structure maps to QMI TLVs, including primitive field types, optional flags, fixed and variable arrays, nested structs, string limits, offsets, element sizes, array lengths, TLV types, and terminators.

## Important APIs/Data Structures

- Static nested schemas describe reusable structs such as CE target pipe config, CE service-pipe config, shadow register config, memory region/config/segment data, RF chip/board/SOC info, and firmware version info.
- Public `const struct qmi_elem_info ..._ei[]` arrays cover every WLFW request, response, and indication declared in the header.
- Common schema patterns include `QMI_OPT_FLAG` for `*_valid`, `QMI_DATA_LEN` for `*_len`, `QMI_UNSIGNED_*_BYTE` and `QMI_SIGNED_*_BYTE` primitives, `QMI_STRUCT` nested objects, `QMI_STRING` build ids/timestamps, `QMI_ARRAY` fixed arrays, `QMI_VAR_LEN_ARRAY` variable arrays, and `QMI_EOTI` terminators.
- Separate host-capability schemas include normal and 8-bit variants for firmware compatibility.

## Control Flow

The file has no functions or runtime branching. Control flow is data-driven by the Linux QMI encoder/decoder, which walks the selected element-info array when `qmi_send_request()`, transaction decoding, or indication decoding is performed. Each array entry tells QMI how to find a field inside the corresponding C struct through `offsetof()` and how to encode or decode that field on the wire.

## Dependencies

The file includes `qmi_wlfw_v01.h`, and all offsets, sizes, array maxima, and message schemas must match that header. It depends on Linux QMI core interpretation of `struct qmi_elem_info`, QMI TLV type numbers, and QMI data-type constants. It also depends on firmware using the same WLFW v01 wire ABI.

## Integration Points

`qmi.c` passes these arrays into `qmi_txn_init()`, `qmi_send_request()`, and QMI indication handler registration. The arrays are therefore the serialization layer for ath10k QMI bring-up: indication registration, MSA info/ready, host/capability requests, board-data download, calibration metadata, WLAN config/mode, firmware logging, and FW/MSA-ready indications all depend on matching schemas here.

## Risks

Because the code is schema data rather than logic, the main risk is silent structural mismatch. A wrong `offsetof()`, `elem_size`, `array_len`, TLV type, optional-valid pairing, or max length can produce malformed QMI messages or misdecoded responses while still compiling. Variable-length array schemas are especially sensitive because both length and data fields must use matching names, limits, and offsets. Compatibility quirks such as the host-capability 8-bit schema must be preserved for affected firmware.

## Test/Build Signals

Build signals include successful compilation of all `offsetof()` references against the header and exported schema arrays resolving for `qmi.c`. Runtime signals are successful WLFW QMI transactions without encode/decode errors: indication registration, capability response decoding, BDF chunk upload, calibration report, MSA memory negotiation, WLAN config/mode setting, and indication decode for FW-ready/MSA-ready. Fuzzing or protocol tests should compare encoded TLVs against WLFW v01 specifications.
