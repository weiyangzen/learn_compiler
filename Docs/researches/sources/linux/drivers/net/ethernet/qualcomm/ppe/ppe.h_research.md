# Research: sources/linux/drivers/net/ethernet/qualcomm/ppe/ppe.h

## Purpose
This header defines the PPE driver's private device container shared by platform, hardware-configuration, and debugfs code.

## Important APIs/Data Structures
- `struct ppe_device` stores the Linux `device`, PPE `regmap`, clock rate, number of ports, debugfs root dentry, interconnect path count, and flexible `icc_paths` array marked with `__counted_by`.
- Forward declarations avoid requiring full definitions of `struct device`, `struct regmap`, and `struct dentry`.

## Control Flow
The header contains no executable code. It defines the shared state that `ppe.c` allocates and that `ppe_config.c` and `ppe_debugfs.c` consume.

## Dependencies
It includes compiler and interconnect headers for `__counted_by` and `struct icc_bulk_data`. Consumers must include the Linux APIs they use to manipulate the pointed-to objects.

## Integration Points
`ppe.c` owns allocation and initialization of `struct ppe_device`. `ppe_config.c` uses the `regmap`, `dev`, `num_ports`, and clock-derived resources for hardware programming. `ppe_debugfs.c` stores and removes the debugfs root.

## Risks
The flexible array requires allocation with enough space for `num_icc_paths`; incorrect allocation would corrupt memory. `num_ports` drives table initialization bounds, so mismatch with hardware/register tables can program invalid registers or skip ports.

## Test/Build Signals
Compile-time coverage comes from all PPE objects including the header. Runtime validation is indirect through successful ICC setup, hardware config, and debugfs creation using the same `ppe_device`.
