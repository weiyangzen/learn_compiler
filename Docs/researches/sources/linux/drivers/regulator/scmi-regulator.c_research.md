# Research: sources/linux/drivers/regulator/scmi-regulator.c

## Purpose
This file implements a regulator driver layered on top of the ARM SCMI Voltage Protocol. It creates Linux regulator devices for voltage domains described by firmware and referenced by device-tree regulator child nodes.

## Important APIs and Data Structures
`struct scmi_regulator` represents one voltage domain, storing the SCMI domain ID, SCMI device, protocol handle, OF node, regulator descriptor, and config. `struct scmi_regulator_info` stores the domain count and a sparse array of domain-to-regulator pointers. The ops tables split support into fixed regulators, linear voltage regulators, and discrete voltage regulators. SCMI calls go through `voltage_ops`, including `config_set`, `config_get`, `level_get`, `level_set`, `info_get`, and `num_domains_get`.

## Control Flow
`scmi_regulator_probe()` obtains the SCMI voltage protocol, reads the number of voltage domains, allocates the sparse regulator table, scans the SCMI platform node's `regulators` child, and records valid child nodes by their `reg` domain number. It then initializes each recorded domain with `scmi_regulator_common_init()`, which fetches SCMI voltage metadata, rejects negative-voltage domains, names and fills the descriptor, and selects fixed, linear, or discrete voltage mapping. Successful descriptors are registered with the regulator framework. Removal releases OF node references.

## Dependencies
The driver depends on the SCMI core and Voltage Protocol, OF nodes, regulator framework, and linear-range/table regulator helpers. It relies on firmware-provided voltage domain metadata to determine supported voltage levels.

## Integration Points
Device tree binds regulator child nodes under the SCMI Voltage Protocol node's `regulators` child; each child `reg` property maps to an SCMI voltage domain. Regulator enable and voltage changes are forwarded to SCMI firmware, not direct hardware registers. Consumer constraints and init data are matched by full OF node name.

## Risks
`voltage_ops` is a file-scope pointer, so multiple SCMI instances rely on the latest protocol pointer being compatible with all active callbacks. Invalid domain nodes are skipped after logging or silent error paths, so a partially registered regulator set is possible. Fixed regulators only expose status operations and no voltage listing callback. Negative-voltage domains are intentionally unsupported.

## Test and Build Signals
Build signals require SCMI protocol and regulator framework support. Runtime checks should include zero-domain firmware, malformed `reg` properties, duplicate domain nodes, segmented fixed and linear voltage domains, discrete voltage tables, negative-voltage rejection, enable/disable forwarding to SCMI config calls, and OF node reference cleanup on driver removal.
