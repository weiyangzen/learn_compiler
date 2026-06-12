# Research: sources/linux/tools/testing/selftests/bpf/xdp_features.h

## Purpose
This header defines the lightweight control protocol shared by the XDP feature DUT and tester userspace code. It provides command IDs, fixed UDP/TCP ports, and the TLV message header.

## Important APIs/data structures
- `enum test_commands` defines `CMD_STOP`, `CMD_START`, `CMD_ECHO`, `CMD_ACK`, `CMD_GET_XDP_CAP`, and `CMD_GET_STATS`.
- `DUT_CTRL_PORT` and `DUT_ECHO_PORT` select TCP control and UDP echo ports.
- `struct tlv_hdr` contains big-endian `type`, big-endian `len`, and a flexible `data[]` payload.

## Control flow
The header has no control flow. `xdp_features.c` fills `struct tlv_hdr`, sends commands over TCP or UDP, and uses `len` to validate received messages and copy optional payload data.

## Dependencies
It depends on Linux integer/endian types such as `__be16`, `__u8`, and consumers including appropriate UAPI headers before use.

## Integration points
It is the ABI between tester and DUT instances of the XDP feature test. Any BPF or userspace component interpreting control messages must preserve these command numbers and network-byte-order fields.

## Risks
- The protocol has no version field or authentication, so mixed binaries or unintended listeners can produce confusing failures.
- Flexible payload size is bounded only by caller buffers.
- Changing command numeric order would break cross-version tester/DUT compatibility.

## Test/build signals
Build signal is successful inclusion by `xdp_features.c`. Runtime signal is correct command/ack exchange between DUT and tester, especially `CMD_GET_XDP_CAP` and `CMD_GET_STATS` payload decoding.
