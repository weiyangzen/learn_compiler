# Research: sources/linux/sound/usb/qcom/usb_audio_qmi_v01.h

## Purpose
This header defines the Qualcomm USB audio QMI service identifiers, message IDs, wire structs, enums, maximum message lengths, and extern declarations for the QMI element arrays.

## Important APIs/Data Structures
The service constants are `UAUDIO_STREAM_SERVICE_ID_V01` (`0x41D`) and `UAUDIO_STREAM_SERVICE_VERS_V01` (`0x01`). Request, response, and indication all use message ID `0x0001` through `QMI_UAUDIO_STREAM_REQ_V01`, `QMI_UAUDIO_STREAM_RESP_V01`, and `QMI_UAUDIO_STREAM_IND_V01`.

`struct mem_info_v01` carries DSP-visible IOVA, USB-host DMA address, and size. `struct apps_mem_info_v01` groups event ring, data transfer ring, sync transfer ring, transfer buffer, and DCBA memory information. USB interface and endpoint descriptor mirror structs carry selected descriptor fields. Enums define stream request status, device indication events, and USB speed values.

`struct qmi_uaudio_stream_req_msg_v01` contains enable/disable, USB token, and optional audio format/channel/rate/buffer/service interval fields. `struct qmi_uaudio_stream_resp_msg_v01` returns status, token, descriptors, UAC metadata, xHCI memory info, interrupter, speed, and controller data. `struct qmi_uaudio_stream_ind_msg_v01` reports device events and can carry similar descriptor/memory information.

## Control Flow
The header has no executable logic. It defines the message contract consumed by QMI encoding tables in `usb_audio_qmi_v01.c` and by request/response logic in `qc_audio_offload.c`.

## Dependencies
The structures use Linux fixed-width types such as `u8`, `u16`, `u32`, and `u64`, QMI response type `struct qmi_response_type_v01`, and `struct qmi_elem_info` extern declarations from the QMI framework.

## Integration Points
`qc_audio_offload.c` uses these structs as decoded request buffers and response/indication payloads. The QMI metadata file uses the same definitions to build encoder/decoder arrays. The DSP client must implement the same service/version/message schema.

## Risks
The request token packing is interpreted outside this header by masks in `qc_audio_offload.c`; schema changes must keep those bit fields coordinated. Max message length constants must remain large enough for the encoded optional fields. Since several fields are optional through paired `*_valid` flags, producers must set validity flags whenever they populate a value or the client will ignore it.

## Test/Build Signals
Build validation checks that the extern element arrays and message structs agree with the C compiler. Runtime validation is successful QMI negotiation with service `0x41d` version `1`, valid stream request decoding, and client acceptance of response and indication payloads at or below the declared max lengths.
