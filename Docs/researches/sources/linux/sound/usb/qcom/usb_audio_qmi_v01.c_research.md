# Research: sources/linux/sound/usb/qcom/usb_audio_qmi_v01.c

## Purpose
This file defines the QMI element metadata arrays for the Qualcomm USB audio stream service version 01. These arrays tell the Linux QMI encoder/decoder how to serialize and deserialize the request, response, indication, descriptor, and memory-info structs declared in `usb_audio_qmi_v01.h`.

## Important APIs/Data Structures
The exported arrays are `qmi_uaudio_stream_req_msg_v01_ei[]`, `qmi_uaudio_stream_resp_msg_v01_ei[]`, and `qmi_uaudio_stream_ind_msg_v01_ei[]`. Static nested arrays describe shared structs: `mem_info_v01_ei[]`, `apps_mem_info_v01_ei[]`, `usb_endpoint_descriptor_v01_ei[]`, and `usb_interface_descriptor_v01_ei[]`.

Each `struct qmi_elem_info` entry specifies QMI data type, element length and size, array mode, TLV type, destination offset, and nested element info for struct fields. Optional fields are represented with a `QMI_OPT_FLAG` entry followed by the value entry using the same TLV.

## Control Flow
There is no active control flow. At runtime, QMI core code walks these arrays when `qc_audio_offload.c` receives a stream request or sends a stream response/indication. The arrays terminate each struct with `QMI_EOTI`.

## Dependencies
The file depends on `<linux/soc/qcom/qmi.h>` for `struct qmi_elem_info`, QMI data-type constants, and the common response element array. It depends on `usb_audio_qmi_v01.h` for the exact C struct layouts and message constants.

## Integration Points
`qc_audio_offload.c` passes `qmi_uaudio_stream_req_msg_v01_ei` to `qmi_handle_init()` message handlers, and passes the response/indication arrays to `qmi_send_response()` and `qmi_send_indication()`. The schema must match the DSP client's expected TLV contract for stream enable/disable and device events.

## Risks
The metadata uses `offsetof()` into C structs, so any struct field reordering or type-size change in the header must be mirrored by the intended wire format. Incorrect TLV IDs or missing optional flags would make the DSP and kernel disagree silently or fail decode. Nested memory and descriptor structs are reused in multiple messages, so a mistake in a shared element array affects responses and indications.

## Test/Build Signals
Build validation catches missing fields or type-name mismatches through `offsetof()` and array references. Runtime validation is successful QMI decode of stream requests and successful DSP decode of responses/indications, especially optional descriptor and memory fields. QMI tracing or client-side logs should show the expected TLV IDs and lengths.
