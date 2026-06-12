# Research: sources/linux/drivers/net/netdevsim/netdevsim.h

## Purpose
This header is the central private contract for the netdevsim driver. It defines simulator constants, shared data structures, feature-specific state blocks, resource identifiers, and cross-file function prototypes with configuration-dependent stubs.

## Important APIs/Data Structures
Major structures include `struct netdevsim`, `struct nsim_dev`, `struct nsim_dev_port`, `struct nsim_bus_dev`, `struct nsim_vf_config`, `struct nsim_ipsec`, `struct nsim_macsec`, `struct nsim_dev_health`, and `struct nsim_dev_hwstats`. It also defines resource enums for devlink FIB/rule/nexthop accounting and helper predicates such as `nsim_esw_mode_is_legacy`, `nsim_esw_mode_is_switchdev`, `nsim_dev_port_is_pf`, and `nsim_dev_net`.

## Control Flow
The header itself has no runtime flow, but it defines how subsystem lifecycle calls compose: bus/device setup calls driver probe and port add, port creation calls netdevsim/offload init functions, and teardown calls the matching exit functions. Build-time guards replace BPF, psample, IPsec, MACsec, and PSP functions with no-op or fallback stubs when their configs are disabled.

## Dependencies
It includes kernel debugfs, device, ethtool, VLAN, netdevice, PTP mock, u64 stats, devlink, UDP tunnel, XDP, and MACsec headers. Some declarations depend on external types supplied by BPF, XFRM, PSP, TC, and devlink subsystems.

## Integration Points
Every netdevsim source file includes this header for shared state. It connects the bus layer, devlink device layer, netdevice layer, FIB offload, health reporters, hwstats, psample, UDP tunnel offload, BPF, IPsec, MACsec, PSP, and TC setup code.

## Risks
Because `struct netdevsim` and `struct nsim_dev` are shared across many files, field lifetime and locking assumptions are cross-module. Feature stubs must preserve behavior expected by callers when configs are disabled. Fixed constants such as SA counts, MACsec table sizes, UDP tunnel ports, and XDP MTU limits are part of simulator test behavior.

## Test/Build Signals
Build the driver across configurations with and without optional BPF, psample, XFRM offload, MACsec, and PSP support. Compile failures here usually signal mismatched prototypes or missing stubs. Runtime validation is indirect through all netdevsim subsystem tests.
