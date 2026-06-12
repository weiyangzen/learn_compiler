# Research: sources/linux/drivers/net/ethernet/mscc/ocelot.h

## Purpose
`ocelot.h` is the local header for the Microsemi Ocelot switch library. It pulls in the required Linux and SoC register headers, defines local constants and private helper structures, declares cross-file Ocelot APIs, and provides a register-to-target decoding helper.

## Important APIs/data structures
Important constants include `OCELOT_STANDALONE_PVID`, `OCELOT_BUFFER_CELL_SZ`, `OCELOT_STATS_CHECK_DELAY`, `OCELOT_PTP_QUEUE_SZ`, and `OCELOT_JUMBO_MTU`.

Local structures include `struct ocelot_port_tc`, `struct ocelot_port_private`, `struct ocelot_pgid`, and `struct ocelot_multicast`. These hold traffic-control offload state, netdev/phylink private port state, multicast destination PGID allocation state, and MDB software shadow state.

The header declares APIs for bridge number lookup, MAC table learn/forget, port/netdev translation, port probe/release/devlink handling, traps, mirroring, stats, MAC merge, and preemptible traffic class updates. It also declares notifier blocks and `ocelot_devlink_ops` used by companion files.

## Control flow
This header has no runtime control flow except the inline helper `ocelot_reg_to_target_addr()`, which decodes an `enum ocelot_reg` into a register target and target-local address using `TARGET_OFFSET`, `REG_MASK`, and `ocelot->map`.

## Dependencies
The header depends on Linux Ethernet, VLAN, timestamping, phylink, platform-device, and regmap types. It also depends on SoC Ocelot register and subsystem headers under `soc/mscc`, plus local queue system and rewrite helper headers.

Several declared functions are implemented in `ocelot.c`, while others are implemented in companion files such as netdev, devlink, stats, MAC merge, and switchdev modules.

## Integration points
This file is the shared declaration point for the Ocelot library. Platform drivers and sibling modules include it to access local private structures and function declarations that are not part of the broader public SoC header.

`struct ocelot_port_private` bridges generic `struct ocelot_port` state to Linux netdev and phylink objects. The declared notifier blocks integrate the library with netdevice and switchdev event handling.

## Risks
Changing structure layouts affects companion source files that embed or cast these objects. The local `struct ocelot_pgid` and `struct ocelot_multicast` definitions must stay consistent with the allocation and list-management logic in `ocelot.c`.

The inline register decoder assumes register enums encode target and offset in the expected bit fields and that `ocelot->map` is populated for every target. Incorrect maps or enum encodings lead to wrong MMIO/register accesses.

## Test/build signals
Build signals include successful compilation of all Ocelot library objects that include this header, no missing declarations for exported helpers, and type compatibility with phylink, devlink, switchdev, and SoC register headers.

Runtime validation is indirect: successful port probe, bridge/switchdev event handling, devlink port setup, stats polling, mirroring, traps, and MAC merge behavior all exercise declarations and structures from this header.
