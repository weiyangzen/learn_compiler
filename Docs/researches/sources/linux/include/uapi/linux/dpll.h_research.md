# Research: sources/linux/include/uapi/linux/dpll.h

## Purpose
This header is an auto-generated generic netlink UAPI for Digital Phase Locked Loop devices. It exposes device and pin identity, status, configuration, and notification attributes for synchronization hardware such as PPS and SyncE clocks.

## Important APIs/data structures
The family is named `dpll` with version `1`, generated from `Documentation/netlink/specs/dpll.yaml`. Device state enums include `dpll_mode`, `dpll_lock_status`, `dpll_lock_status_error`, `dpll_clock_quality_level`, and `dpll_type`. Pin enums include `dpll_pin_type`, `dpll_pin_direction`, `dpll_pin_state`, and `dpll_pin_capabilities`.

Attribute enums are split into device attributes `enum dpll_a` and pin attributes `enum dpll_a_pin`. Device attributes cover ID, module name, clock ID, mode, supported modes, lock status, temperature, type, quality, phase offset monitor, averaging factor, and frequency monitor. Pin attributes cover IDs, labels, type, direction, frequencies, priority, state, parent relationships, phase adjustment, phase offset, fractional frequency offset, eSync controls, reference sync, and measured frequency. Commands include device and pin ID get, get, set, create notification, delete notification, and change notification. The multicast group is `monitor`.

## Control flow
Userspace discovers a DPLL or pin with an ID-get command, reads details with get commands, changes mutable attributes with set commands, and subscribes to the monitor multicast group for create, delete, and change events. Numeric values using temperature, phase offset, fractional frequency offset, and measured frequency may need scaling by the divider macros.

## Dependencies
This header has no included headers because it only defines constants and enums. It depends on the generic netlink/YNL generated ABI model and the YAML spec that generated it.

## Integration points
It integrates with netlink tooling, YNL-generated clients, time synchronization daemons, network drivers exposing SyncE, GNSS, oscillator, and PPS inputs, and monitoring systems that need lock status or quality changes.

## Risks
The file is generated, so manual edits would be overwritten by `tools/net/ynl/ynl-regen.sh`. Enum values begin at 1 for most public value enums, while `dpll_feature_state` begins at 0, so clients must not assume all enums share the same invalid value. Unit dividers are easy to miss and can cause thousandfold display or configuration errors.

## Test/build signals
Build signals should include regeneration from the YAML spec and comparison against this header. Netlink tests should validate family discovery, attribute policy compatibility, get/set round trips for mutable fields, and monitor multicast delivery for device and pin lifecycle events.
