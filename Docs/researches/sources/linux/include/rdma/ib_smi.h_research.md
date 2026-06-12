# Research: sources/linux/include/rdma/ib_smi.h

## Purpose
`ib_smi.h` defines Subnet Management Interface wire structures and constants for SMPs, subnet attributes, port/node info, VL weights, and standard subnet management traps.

## Important APIs/Data Structures
- `struct ib_smp` is the packed Subnet Management Packet layout, including directed-route fields, M_Key, data payload, and path arrays.
- Attribute IDs cover node description/info, switch info, GUID info, port info, P_Key, SL-to-VL, VL arbitration, forwarding tables, SM info, vendor diagnostics, and LED info.
- `struct ib_port_info`, `struct ib_node_info`, and `struct ib_vl_weight_elem` model common SMP payloads.
- `ib_get_smp_direction()` tests the directed-route direction bit.
- `ib_init_query_mad()` initializes a basic LID-routed GET query MAD.

## Control Flow
Subnet management code initializes an SMP, sets the attribute and routing fields, sends it via MAD infrastructure, and decodes responses into the defined payload structures. Trap constants identify notice records for link, capability, GUID, M_Key, P_Key, and Q_Key events.

## Dependencies
The header depends on `rdma/ib_mad.h` for management class and method constants.

## Integration Points
SMI definitions integrate with MAD QP0 traffic, subnet manager agents, switch/port discovery, and trap handling. `ib_init_query_mad()` provides a common initializer for management queries.

## Risks
SMPs are packed wire structures with many bitfields encoded inside bytes, but represented as raw fields here. Code must mask and shift carefully. Directed-route path arrays are limited by `IB_SMP_MAX_PATH_HOPS`. M_Key and trap handling are security-sensitive.

## Test/Build Signals
Signals include SMI users compiling, SMP query construction with correct base/class/method values, directed-route direction decoding, port/node info parsing, and subnet trap handling in management tests.
