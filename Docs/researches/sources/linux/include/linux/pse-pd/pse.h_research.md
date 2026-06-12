# Research: sources/linux/include/linux/pse-pd/pse.h

## Purpose
Defines the Power Sourcing Equipment controller API used for PoDL and Clause 33 Ethernet power delivery control.

## Important APIs/Data Structures
Key types include `struct pse_controller_ops`, `struct pse_controller_dev`, `struct pse_pi`, `struct pse_control_config`, `struct ethtool_pse_control_status`, `struct pse_irq_desc`, and `enum pse_budget_eval_strategies`. Constants include `MAX_PI_CURRENT` and `MAX_PI_PW`.

## Control Flow
Controller drivers fill `pse_controller_ops`, register a `pse_controller_dev`, and optionally wire IRQ mapping. Consumers obtain `struct pse_control` from device tree, then ethtool-facing helpers get status, set admin state, set power limits, and set priority. Disabled PSE controller builds return `-EOPNOTSUPP`, `-ENOENT`, or false.

## Dependencies
Includes list, netlink, kfifo, regulator driver support, ethtool UAPI headers, device tree, PHY, and module ownership types.

## Integration Points
Bridges Ethernet PHY/device-tree PSE descriptions, ethtool netlink configuration, regulators, interrupt notifications, and PSE controller drivers.

## Risks
Mandatory callbacks such as admin state and power status must be implemented by controllers. Static/dynamic budget strategy selection affects whether core or hardware owns power allocation and priority decisions.

## Test/Build Signals
Build with and without `CONFIG_PSE_CONTROLLER`. Runtime tests should validate ethtool status/config paths, IRQ notification mapping, power limit range allocation, and device-tree PI parsing.
