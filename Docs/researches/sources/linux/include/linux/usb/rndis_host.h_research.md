# Research: sources/linux/include/linux/usb/rndis_host.h

## Purpose
Defines Remote NDIS message structures, constants, and helper declarations for USB RNDIS host networking.

## Important APIs/Data Structures
Packed structures model RNDIS headers and messages: initialize, halt, query, set, reset, keepalive, indications, completions, and data packets. Constants define control buffer size, control timeout, status codes, and message types used between host and RNDIS device.

## Control Flow
The RNDIS host driver sends encapsulated control messages over USB control pipes, waits for completions, configures packet filters and OIDs, and wraps/unwraps network frames using the RNDIS data header.

## Dependencies
Depends on USB net infrastructure and little-endian packed message formats expected by RNDIS devices.

## Integration Points
Integrates USB CDC/RNDIS devices with Linux network interfaces through usbnet-style drivers and Microsoft RNDIS control protocol handling.

## Risks
RNDIS structures are wire ABI and must stay packed and little-endian. Control response lengths and offsets require validation to avoid malformed-device issues. Timeout handling affects probe and link setup reliability.

## Test/Build Signals
Signals include RNDIS USB NIC probe, initialize/query/set exchanges, packet-filter setup, data TX/RX framing, reset/keepalive behavior, and malformed response rejection.
