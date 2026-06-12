# Research: sources/linux/include/linux/hid-over-spi.h

## Purpose
This header defines HID-over-SPI protocol constants, input/output report headers, command response types, power state values, and device descriptor structure.

## Important APIs/Data Structures
Important elements include `enum input_report_type`, `enum output_report_type`, `enum hidspi_power_state`, input header bit masks, `struct input_report_body_header`, `struct input_report_body`, `struct output_report_header`, `struct output_report`, and `struct hidspi_dev_descriptor`.

## Control Flow
SPI transport code validates input headers, extracts protocol version, reported length, last-fragment flag, and sync byte, then dispatches by input report type. Output paths build descriptor, report, feature, input-request, and command-content packets using output report headers.

## Dependencies
It depends on `linux/bits.h` for masks and `linux/types.h` for fixed-size and little-endian types.

## Integration Points
This file is consumed by HID-over-SPI controller/transport drivers and bridges those drivers to the generic HID report parser by defining the framing around HID report descriptors and report payloads.

## Risks
Fragment length units, sync validation, and packed body header lengths must be exact. Power commands and descriptor responses are protocol-visible, so enum value drift would break interoperability.

## Test/Build Signals
Build coverage should compile HID SPI transport users. Runtime signals include correct descriptor reads, fragmented input reassembly, command responses, feature report exchanges, and set-power transitions.
