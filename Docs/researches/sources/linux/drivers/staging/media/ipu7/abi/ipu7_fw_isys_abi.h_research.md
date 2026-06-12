# Research: sources/linux/drivers/staging/media/ipu7/abi/ipu7_fw_isys_abi.h

## Purpose
This header defines the IPU7 input-system firmware ABI: queue topology, stream and capture command types, MIPI/format enums, stream configuration, buffer sets, response tokens, send tokens, and ISYS-specific error codes.

## Important APIs/Data Structures
- Queue macros divide syscom queues into output response/log queues and input device/per-stream message queues.
- `enum ipu7_insys_resp_type` and `enum ipu7_insys_send_type` define stream lifecycle and capture messages.
- MIPI enums define virtual channels, ports, data types, frame formats, DPCM, and destination options.
- `struct ipu7_insys_stream_cfg` describes input pins, output pins, port, VC, and message maps.
- `struct ipu7_insys_buffset` supplies output buffer addresses and per-frame capture flags.
- `struct ipu7_insys_resp` is firmware-to-host response payload.
- `struct ipu7_insys_send_queue_token` is host-to-firmware queue token metadata.

## Control Flow
Host code opens a stream by sending a stream config via a per-stream input queue, sends capture buffer sets, and receives ACK/DONE/PIN_DATA_READY/SOF/EOF responses from the output message queue. Message-map bitmasks control whether firmware sends responses and/or interrupts.

## Dependencies
It includes `ipu7_fw_common_abi.h` for address and error primitives. The file self-includes through its own guard, which is harmless but unusual.

## Integration Points
`ipu7-fw-isys.c` uses queue constants and token structures to initialize syscom and send commands. ISYS video/queue/subdevice code outside this work item builds `stream_cfg` and `buffset` payloads. CSI PHY and CSI2 setup provide the port/lane/link context that must match stream config.

## Risks
Queue index arithmetic is central: an off-by-one stream handle can write tokens to the wrong queue. Packed structure sizes must match firmware. Message-map mistakes can lead to missing completion interrupts or unbounded waiting. The global maximum stream and queue counts constrain higher-level ISYS resource allocation.

## Test/Build Signals
Compile checks ensure token sizes and enum names match consumers. Runtime signals include successful stream open/start/capture/close acknowledgements, response parsing, and firmware errors mapped to the defined error groups.
