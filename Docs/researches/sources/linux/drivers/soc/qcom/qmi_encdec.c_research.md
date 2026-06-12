# Research: sources/linux/drivers/soc/qcom/qmi_encdec.c

## Purpose
`qmi_encdec.c` is the generic Qualcomm QMI TLV encoder/decoder helper. It converts descriptor-driven C structures into QMI wire messages and decodes QMI wire messages back into C structures. It also exports the common response descriptor `qmi_response_type_v01_ei`.

## Important APIs/Data Structures
The public APIs are `qmi_encode_message()` and `qmi_decode_message()`. They wrap or unwrap `struct qmi_header` and call the recursive internal encoder/decoder over `struct qmi_elem_info` arrays. The exported `qmi_response_type_v01_ei` describes the standard QMI result/error TLV used by many responses.

Internal helpers include `qmi_encode_basic_elem()`, `qmi_encode_struct_elem()`, `qmi_encode_string_elem()`, `qmi_decode_basic_elem()`, `qmi_decode_struct_elem()`, `qmi_decode_string_elem()`, `find_ei()`, and `qmi_calc_min_msg_len()`. Macros perform TLV header handling and little-endian integer conversion.

## Control Flow
Encoding starts in `qmi_encode_message()`, which allocates a zeroed buffer for header plus caller-provided payload limit. If a C structure is present, `qmi_encode()` walks its descriptor entries. At top level it reserves TLV header space, writes elements by type, accumulates TLV length, and emits a TLV header when a top-level element is complete. Optional fields are controlled by `QMI_OPT_FLAG`; unset flags skip all entries for that TLV. Variable arrays consume a preceding `QMI_DATA_LEN`.

Decoding starts in `qmi_decode_message()`, skips the QMI header, and calls `qmi_decode()`. At level 1 it decodes TLV type/length, finds a matching descriptor, skips unknown optional TLVs, and rejects unknown mandatory TLVs. Nested structures decode sequentially without TLV headers. Strings are NUL-terminated after bounds checks.

## Dependencies
The file depends on kernel allocation, endian helpers, errno, string handling, modules, and `linux/soc/qcom/qmi.h` for descriptor and header definitions. It is used by `qmi_interface.c` for live QRTR QMI messaging and by descriptor modules such as `qcom_pdr_msg.c`.

## Integration Points
Any QMI client/server using `qmi_interface.c` relies on this descriptor interpreter for request, response, and indication payloads. The descriptor format is the integration contract: arrays, optional fields, nested structs, TLV types, and offsets must match the C structure and remote QMI protocol.

## Risks
This file is a protocol parser and serializer, so bounds and length accounting are the main risk areas. Incorrect descriptors can still cause encode/decode errors or malformed output even if the core code is correct. `qmi_decode_message()` does not explicitly validate that `len` is at least `sizeof(struct qmi_header)` before subtracting; callers must provide complete QMI packets. Pointer arithmetic on `void *` relies on kernel/compiler extensions. Optional TLV skipping and nested string length handling are subtle and should be regression-tested with malformed messages.

## Test/Build Signals
The module exports `qmi_encode_message`, `qmi_decode_message`, and `qmi_response_type_v01_ei`. Build coverage requires QMI public headers and descriptor users. Runtime signals are successful QMI transactions in drivers using `qmi_interface.c`, no parser errors in logs, and correct handling of optional/variable-length TLVs. There is no in-file self-test.
