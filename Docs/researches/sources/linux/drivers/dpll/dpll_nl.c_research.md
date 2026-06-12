# Research: sources/linux/drivers/dpll/dpll_nl.c

## Purpose
This is generated generic-netlink glue for the DPLL family. It defines attribute validation policies, split-op tables, multicast groups, and the `genl_family` registration descriptor used by the handwritten netlink implementation.

## Important APIs/Data Structures
Key data structures are the `nla_policy` arrays for nested attributes such as `dpll_pin_parent_device_nl_policy`, `dpll_pin_parent_pin_nl_policy`, and `dpll_reference_sync_nl_policy`; the static command policies for `DEVICE_ID_GET`, `DEVICE_GET`, `DEVICE_SET`, `PIN_ID_GET`, `PIN_GET`, and `PIN_SET`; the `dpll_nl_ops[]` split-op table; and `struct genl_family dpll_nl_family`.

## Control Flow
There is no dynamic control flow beyond generic-netlink dispatch. Kernel generic-netlink code consults the policy arrays to validate attributes, then dispatches commands to callback functions declared in `dpll_nl.h` and implemented in `dpll_netlink.c`. The `monitor` multicast group is attached to the family for asynchronous notifications.

## Dependencies
The file depends on the generated header `dpll_nl.h`, generic-netlink headers, and `uapi/linux/dpll.h` for command and attribute IDs. It assumes the callback implementations exist elsewhere and match the signatures referenced in the split-op table.

## Integration Points
`dpll_netlink.c` supplies all callback bodies named in `dpll_nl_ops[]`. Any userspace DPLL tool depends indirectly on the command grammar established here because it defines which attributes are accepted for each command.

## Risks
Because this file is generated, manual edits would be lost and are explicitly forbidden. The main risk is schema drift between `Documentation/netlink/specs/dpll.yaml`, the generated policies here, and the handwritten handlers in `dpll_netlink.c`.

## Test/Build Signals
Build signals are strong because bad policy declarations or missing callbacks fail at compile/link time. Runtime signals include validation failures before handlers run, especially for out-of-range enums and malformed nested attributes.
