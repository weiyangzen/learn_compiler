# Research: sources/linux/drivers/regulator/virtual.c

## Purpose
This file implements a virtual regulator consumer intended only for testing and debugging. It exposes sysfs knobs that let a developer set voltage constraints, current-limit constraints, and operating mode on a named regulator supply.

## Important APIs and Data Structures
- `struct virtual_consumer_data` stores the target regulator, lock, cached enabled state, voltage/current bounds, and mode.
- Sysfs attributes `min_microvolts`, `max_microvolts`, `min_microamps`, `max_microamps`, and `mode` call regulator consumer APIs.
- `update_voltage_constraints()` applies voltage bounds and toggles enable state based on whether voltage constraints are complete.
- `update_current_limit_constraints()` does the same for current limits.
- OF compatible `regulator-virtual-consumer` supports a DT-driven default supply path.

## Control Flow
Probe logs a one-time warning that the driver is for testing, allocates state, chooses a supply name from platform data or `default` for DT, obtains the regulator, creates the sysfs attribute group, caches the current mode, and stores driver data.

Each sysfs setter parses a numeric value or mode string, locks the state, updates the cached requested value, and invokes the relevant regulator operation. Setting both min and max voltage/current can enable the regulator; clearing the active constraint pair can disable it. Remove removes sysfs files and disables the regulator if this driver enabled it.

## Dependencies
- Regulator consumer API for voltage, current limit, mode, enable, and disable.
- Sysfs attribute support and mutex locking.
- Optional OF compatible and `default-supply` binding behavior.
- Platform data may provide a direct regulator supply name.

## Integration Points
- Platform driver name and alias are `reg-virt-consumer`.
- The driver intentionally acts as a consumer, not a provider.
- Device-tree probing uses `default-supply` because there is no hardware-defined supply name.
- It is useful for manual regulator validation and debug workflows.

## Risks
- This driver is explicitly not production-safe; userspace can perturb regulator voltage/current/mode while other hardware depends on the rail.
- Voltage and current update helpers both manipulate a single cached `enabled` flag, so mixed voltage/current constraint use can produce surprising enable state.
- Invalid sysfs writes generally return `count`, so user scripts may miss rejected inputs.
- No range validation is done before calling regulator APIs beyond simple min/max presence checks.

## Test and Build Signals
- Build requires regulator consumer support, sysfs, platform devices, and optional OF.
- Manual sysfs tests should verify voltage, current, mode, enable, and disable behavior.
- Debug tests should confirm the one-time warning appears only once.
- Remove tests should ensure the regulator is disabled only when this virtual consumer believes it enabled it.
