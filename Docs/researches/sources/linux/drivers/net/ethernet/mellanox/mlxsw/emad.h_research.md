# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/emad.h

## Purpose
`emad.h` defines constants and status decoding for the `mlxsw` EMAD Ethernet management protocol. EMAD frames carry register-access and IPC TLVs between software and switch firmware.

## Important APIs/Data Structures
- Frame and Ethernet header constants define maximum frame length, retry count, destination/source MACs, EtherType, protocol, and version fields.
- TLV type enum defines END, OP, STRING, REG, and LATENCY TLV kinds.
- OP TLV constants define TLV length, classes, request/response values, methods, and `enum mlxsw_emad_op_tlv_status`.
- `mlxsw_emad_op_tlv_status_str()` maps firmware status values to human-readable text.

## Control Flow
This header has no runtime control flow beyond the inline status-to-string switch. EMAD users construct frames from these constants, parse OP TLV status, and use the string helper for diagnostics.

## Dependencies
The header is self-contained and only assumes standard integer types are available through includers. It is consumed by the broader `mlxsw` core/EMAD paths that build and decode management frames.

## Integration Points
Constants here are part of the command/register access path over Ethernet management traffic. The retry count and status strings inform higher-level EMAD request handling and error reporting.

## Risks
Protocol constants must match firmware. Adding new firmware statuses without updating `mlxsw_emad_op_tlv_status_str()` will produce `*UNKNOWN*` diagnostics. The hard-coded MAC/EtherType/header values are protocol contract values and should not be changed casually.

## Test/Build Signals
Build signal is successful inclusion by EMAD users without duplicate definitions. Runtime signal is accurate logging for OP TLV statuses such as busy, unsupported register, bad parameter, and ACK/retransmit.
