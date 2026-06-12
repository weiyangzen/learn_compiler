# Research: sources/linux/include/rdma/opa_smi.h

## Purpose
This header defines OPA subnet management packet structures and helpers, including larger OPA SMP payload formats for LID-routed and directed-route management.

## Important APIs/Data Structures
Important constants include OPA SMP data sizes, maximum path hops, maximum VL/SL/SC counts, permissive LID, and OPA attribute IDs. `struct opa_smp` is the packed management packet with common header fields and a route union for LID or directed-route payloads. It also defines `struct opa_node_description`, `struct opa_node_info`, `OPA_PARTITION_TABLE_BLK_SIZE`, and helpers `opa_get_smp_direction`, `opa_get_smp_data`, `opa_get_smp_data_size`, and `opa_get_smp_header_size`.

## Control Flow
Callers inspect `mgmt_class` to select directed-route versus LID-routed payload storage. The helpers return the correct data pointer, data size, or header size for the selected route format.

## Dependencies
It depends on `rdma/ib_mad.h` and `rdma/ib_smi.h`, reusing IB MAD/SMI definitions while extending packet sizes and formats for OPA.

## Integration Points
OPA management agents and MAD processing code use `opa_smp` when handling OPA MADs. `opa_port_info.h` uses the OPA constants and payload model for PortInfo.

## Risks
The directed-route and LID-routed payload sizes differ; using the wrong helper or casting to `ib_smp` too broadly can truncate or misinterpret data. `opa_get_smp_direction` intentionally casts to `ib_smp`, so only shared header semantics should be assumed.

## Test/Build Signals
Signals include OPA MAD handling builds, SMP query/response tests for both management classes, header-size calculations, path-hop boundary tests, and payload size checks for PortInfo and NodeInfo attributes.
