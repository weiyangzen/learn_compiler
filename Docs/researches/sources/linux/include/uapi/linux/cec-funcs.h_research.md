# Research: sources/linux/include/uapi/linux/cec-funcs.h

## Purpose
This header provides inline helper functions for constructing and decoding HDMI CEC messages in user space and kernel UAPI consumers. It wraps raw `struct cec_msg` byte arrays with named helpers for standard CEC feature groups.

## Important APIs/data structures
The API is a large set of `static inline` functions named `cec_msg_*` to encode messages and `cec_ops_*` to decode operands. It covers one-touch play, routing, standby, recording and timer programming, CEC version and physical address discovery, deck and tuner control, vendor commands, OSD strings, device OSD names, menu/device power status, remote-control passthrough, audio system control, ARC, dynamic audio lipsync, and CDC/HEC/HPD messages. Helper operand structs include digital service IDs, record sources, tuner device info, UI command operands, and feature records.

## Control flow
Encoding helpers set `msg->len`, opcode bytes, operands, broadcast bits, and optional `msg->reply` expectations. Decoding helpers read operands back from fixed byte offsets, often reconstructing big-endian 16-bit or 24-bit values. Some helpers branch on operand type, message length, service ID method, or optional fields.

## Dependencies
It includes `linux/cec.h`, which supplies `struct cec_msg`, opcode constants, logical-address constants, physical-address sentinel values, and operand enums. The helpers also rely on standard inline availability and functions such as `memcpy`/`strlen` through the including environment.

## Integration points
CEC applications, media controller utilities, test tools, and drivers use this file to avoid hand-encoding message bytes. It is tightly integrated with the CEC framework's transmit/receive ioctl API and message opcode definitions.

## Risks
Most helpers do not validate input ranges or received message lengths beyond local clamping for variable payloads, so callers must ensure buffers contain valid CEC messages. Some operands are packed into bit fields manually, making shifts and masks ABI-sensitive. Optional reply setup can cause unexpected waits if callers request replies for messages that do not produce them.

## Test/build signals
Build signals include compiling CEC tools that include both `linux/cec.h` and this helper header. Runtime tests should round-trip encode/decode helpers for each feature group, validate lengths/opcodes/reply fields, and send representative messages through a CEC adapter or CEC emulation tests.
