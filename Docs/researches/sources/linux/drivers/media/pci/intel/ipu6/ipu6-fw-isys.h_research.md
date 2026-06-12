# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-fw-isys.h

## Purpose
This header defines the IPU6 ISYS firmware ABI: queue counts and layout, stream sources, send/response types, frame formats, pin descriptors, stream configuration payloads, frame buffer sets, error records, and proxy tokens. It also declares the ISYS firmware communication APIs.

## Important APIs/data structures
Important enums cover response types, send command types, queue types, stream sources, MIPI virtual channels, frame formats, pin types, MIPI store modes, capture modes, sensor modes, firmware errors, and proxy errors. Important ABI structures include `ipu6_fw_isys_fw_config`, `ipu6_fw_isys_stream_cfg_data_abi`, input/output pin info, frame buffer set, response info, proxy response, and send/receive queue tokens. Constants define IPU6/IPU6SE stream limits, queue bases, queue counts, retry counts, and timeout jiffies.

## Control flow
The header has no executable control flow. Its constants determine how `ipu6-fw-isys.c` lays out queues and how stream code forms firmware command payloads. Response handlers decode firmware output using the structures declared here.

## Dependencies
It includes Linux types and forward-declares `struct device` and `struct ipu6_isys`. It assumes exact ABI alignment with firmware; the comments note that structures are aligned in firmware and not packed locally.

## Integration points
This is the shared contract among ISYS stream/video code, firmware communication code, and firmware itself. CSI2 stream sources and virtual channels connect media graph routing to firmware stream configuration.

## Risks
Any mismatch in enum values, structure layout, queue base indexes, or max stream constants can break firmware communication. IPU6 and IPU6SE have different stream limits; platform data must select queue counts consistently. Because the ABI structures are not packed, compiler/layout assumptions must match firmware expectations.

## Test/build signals
Build signals are successful compilation of ISYS firmware and stream code. Runtime signals include successful stream open/start/capture/stop/close commands and correctly decoded responses for SOF/EOF, pin data, and errors.
