# Research: sources/linux/drivers/firmware/arm_scmi/voltage.c

## Purpose
`voltage.c` implements the standard SCMI Voltage protocol. It discovers voltage domains and voltage levels, exposes domain info/config/level operations, and supports asynchronous level setting when firmware advertises it.

## Important APIs/Data Structures
`enum scmi_voltage_protocol_cmd` defines domain attributes, level description, config get/set, level get/set, and extended-name commands.

`struct voltage_info` stores the number of domains and the domain descriptor array.

`struct scmi_voltage_info` instances, allocated from the public SCMI API type, hold domain ID, name, level table, segmented-level state, negative-voltage flag, and async-level-set support.

Iterator callbacks `iter_volt_levels_*` parse multi-part `VOLTAGE_DESCRIBE_LEVELS` replies.

`voltage_proto_ops` exposes domain count, info lookup, config get/set, and level get/set.

## Control Flow
Initialization reads protocol attributes for domain count, allocates domain descriptors, and queries each domain. For each domain it gets attributes, optional extended name, async capability, and voltage levels through the iterator helper.

Level description validates segmented format as exactly one returned triplet with no remaining entries. Level set uses synchronous `do_xfer()` unless the domain supports async and caller mode is `SCMI_VOLTAGE_LEVEL_SET_AUTO`, in which case it waits for a delayed response and validates the returned domain ID.

## Dependencies
The file depends on `protocols.h`, public SCMI voltage API structures, kernel bitfield helpers, module support, SCMI xfer ops, and iterator/extended-name helpers.

## Integration Points
The protocol registers as `SCMI_PROTOCOL_VOLTAGE`. Regulator or platform consumers obtain `scmi_voltage_proto_ops` through the SCMI handle.

## Risks
Descriptor discovery deliberately skips domains on communication error, leaving those descriptors unusable. Segmented descriptor validation rejects malformed firmware. `__scmi_voltage_get_u32()` requests zero RX size even though it reads `t->rx.buf`, relying on core max-size behavior; changes to xfer allocation semantics could affect it.

## Test/Build Signals
Build is through `DEFINE_SCMI_PROTOCOL_REGISTER_UNREGISTER(voltage, scmi_voltage)`. Runtime signals include "Voltage Version" debug output, domain count warnings for zero domains, populated level tables, successful config/level transactions, and async completion validation.
