# Research: sources/linux/drivers/platform/chrome/wilco_ec/properties.c

## Purpose
This file provides exported helpers for reading and writing Wilco EC properties through the mailbox property protocol. It offers generic property messages and convenience byte-property helpers for other Wilco-related drivers.

## Important APIs/Data Structures
The exported APIs are `wilco_ec_get_property`, `wilco_ec_set_property`, `wilco_ec_get_byte_property`, and `wilco_ec_set_byte_property`. `struct ec_property_request` and `struct ec_property_response` wrap operation code, little-endian property ID bytes, length, and data up to `WILCO_EC_PROPERTY_MAX_SIZE`.

## Control Flow
Get requests zero a request, set `EC_OP_GET`, encode the 32-bit property ID little-endian, send through `send_property_msg`, then copy response length and data into the caller's `struct wilco_ec_property_msg`. Set requests fill `EC_OP_SET`, property ID, requested length, and payload, send the message, and verify the response length matches the requested length.

`send_property_msg` sends `WILCO_EC_MSG_PROPERTY` through `wilco_ec_mailbox`, then validates that the EC echoed the same operation and property ID.

## Dependencies
The file depends on the Wilco EC mailbox API, exported symbols, unaligned little-endian helpers, and property message definitions from `linux/platform_data/wilco-ec.h`.

## Integration Points
Other kernel modules can link against these GPL exports to access Wilco EC configuration properties without duplicating mailbox framing. The helpers share the same mailbox serialization as core Wilco sysfs and telemetry users.

## Risks
There is no local bounds check on `prop_msg->length` before copying set data into the fixed request field, so callers must respect `WILCO_EC_PROPERTY_MAX_SIZE`. Get copies `rs.length` bytes into the caller's message data and likewise assumes the EC response length is valid for the destination structure. Response validation checks op and property ID but not semantic property type.

## Test/Build Signals
Build with `CONFIG_WILCO_EC` and consumers of the exported symbols. Test get/set success, op mismatch, property ID mismatch, response length mismatch on set, byte-property length mismatch, and mailbox error propagation.
