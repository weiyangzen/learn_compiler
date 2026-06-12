# Research: sources/linux/include/rdma/opa_port_info.h

## Purpose
This header defines OPA PortInfo constants, masks, enums, and the packed `struct opa_port_info` wire layout used by subnet management.

## Important APIs/Data Structures
It provides link mode, packet format, CRC mode, link-down/link-init reason, speed, width, capability mask, and field-mask constants. Important structs are `opa_port_states`, `opa_port_state_info`, and packed `opa_port_info`, which contains LID, VL, port state, P_Key/Q_Key counters, link speed/width, CRC, packet format, flit control, pass-through, M_Key, subnet prefix, neighbor MTU, IP addresses, neighbor GUID, capability masks, diagnostics, replay depth, and response-time fields.

## Control Flow
There is no executable flow. Management code reads or writes the packed fields using masks and endian helpers from surrounding code, then sends or receives the structure inside OPA SMP payloads.

## Dependencies
It depends on `rdma/opa_smi.h` for OPA constants such as `OPA_MAX_VLS` and SMP context. It assumes OPA wire endianness and packed layout.

## Integration Points
OPA subnet management agents, port query/modify paths, and provider code use this structure for OPA PortInfo MAD/SMP payloads. Values feed into generic RDMA port attributes and OPA-specific capability checks in `ib_verbs.h`.

## Risks
Packed wire layout and masks are fragile: padding, endian mistakes, or wrong mask interpretation can corrupt management traffic. The file contains many reserved fields and specification-derived magic values, so future spec changes need careful compatibility handling.

## Test/Build Signals
Signals include OPA management builds, exact-size layout checks, PortInfo query/modify traffic, link speed/width decoding tests, link-down reason reporting, and conversion between `opa_port_info` and `ib_port_attr`.
