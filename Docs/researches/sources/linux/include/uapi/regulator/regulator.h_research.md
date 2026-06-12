# Research: sources/linux/include/uapi/regulator/regulator.h

## Purpose
Defines the generic netlink event ABI for regulator framework notifications. User space can subscribe to regulator events such as under-voltage, over-current, regulation failure, thermal warning, enable/disable, and voltage-change transitions.

## Important APIs/Data Structures
- `REGULATOR_EVENT_*` macros define event bitmasks, including fatal events, pre/abort transition events, enable/disable events, and warning bits grouped by `REGULATOR_EVENT_WARN_MASK`.
- `struct reg_genl_event` carries the event bitmask and regulator name.
- Generic netlink attribute and command enums define event message fields and `REG_GENL_CMD_EVENT`.
- `REG_GENL_FAMILY_NAME`, `REG_GENL_VERSION`, and `REG_GENL_MCAST_GROUP_NAME` identify the generic netlink family and multicast group.

## Control Flow
- Kernel regulator code emits generic netlink multicast messages when regulator state changes or faults occur.
- User-space monitors subscribe to `reg_mc_group`, receive `REG_GENL_CMD_EVENT`, parse attributes, and inspect the `event` bitmask in `reg_genl_event`.

## Dependencies
- Includes `<linux/types.h>`; operationally depends on generic netlink infrastructure.

## Integration Points
- Used by power-management monitors, diagnostics, and policy daemons that react to regulator framework events.
- The event bitmask maps kernel regulator notifier events to a stable user-visible message format.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Event bits are combinable; user space must treat the field as a bitmask, not a single enum value.
- Regulator names are fixed-size payload data, so senders and receivers must avoid unterminated or truncated-name assumptions.

## Test/Build Signals
- Build signal is successful compilation of generic-netlink listeners including the header.
- Runtime signals are multicast subscription success and receipt of expected regulator events during voltage/current/enable fault injection or platform tests.

