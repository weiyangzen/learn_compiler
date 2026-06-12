# Research: sources/linux/drivers/media/usb/as102/as102_fw.c

## Purpose
This file loads AS102 firmware from Intel HEX files and uploads it to the device in AS10x firmware packets.

## Important APIs/data structures
Firmware file names are split by single-tuner and dual-tuner mode: `as102_data1_st.hex`, `as102_data2_st.hex`, `as102_data1_dt.hex`, and `as102_data2_dt.hex`. `struct as10x_fw_pkt_t` is the packet layout defined in `as102_fw.h`. Helpers include `atohx()`, `parse_hex_line()`, `as102_firmware_upload()`, and exported `as102_fw_upload()`.

## Control flow
`as102_fw_upload()` selects firmware names using `dual_tuner`, allocates a packet buffer, requests the first firmware file, uploads it line by line, waits 100 ms, then requests and uploads the second file. `as102_firmware_upload()` parses Intel HEX records, updates the extended address when record type `0x04` is seen, sends data records through `bus_adap->ops->upload_fw_pkt`, and sends a two-byte EOF command at the end.

## Dependencies
The file depends on the Linux firmware loader, USB device state in the bus adapter, and the low-level `upload_fw_pkt` callback implemented by the USB transport.

## Integration points
`as102_dvb_register()` invokes `try_then_request_module(as102_fw_upload(...), "firmware_class")` when firmware upload is enabled.

## Risks
The Intel HEX parser is minimal and does not appear to validate checksums. Address and data parsing assumes newline-terminated records. A failed first-stage upload prevents second-stage loading; a firmware lookup failure leaves the driver registered but potentially unusable until later upload.

## Test/build signals
Build requires `FW_LOADER`. Runtime signals include successful request of both firmware blobs and logs that each part loaded successfully. Error paths should be checked with missing firmware files and malformed HEX input.
