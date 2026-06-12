# Research: sources/linux/net/dsa/conduit.c

## Purpose
This file manages DSA conduit devices, meaning the CPU-facing netdevs or LAGs that carry frames between Linux and a switch tree. It augments conduit ethtool operations, adjusts MTU and promiscuity for DSA tag overhead, exposes a sysfs tagger selector, and handles conduit LAG setup/teardown.

## Important APIs and Data Structures
Exported local APIs are `dsa_conduit_setup()`, `dsa_conduit_teardown()`, `dsa_conduit_lag_setup()`, `dsa_conduit_lag_teardown()`, and `__dsa_conduit_hwtstamp_validate()`. The file uses `struct dsa_port` as `dev->dsa_ptr`, stores the original conduit `ethtool_ops` in the CPU port, and installs a `dsa/tagging` sysfs attribute.

## Control Flow
Setup calculates MTU as Ethernet payload plus tag overhead, optionally creates a device link from switch to conduit parent, sets conduit MTU, publishes `dev->dsa_ptr` after a write memory barrier, enables promiscuity if required by the tagger or missing unicast filtering, overrides ethtool methods, and creates the DSA sysfs group. Teardown removes the sysfs group, restores ethtool ops, resets MTU, drops promiscuity, clears `dev->dsa_ptr`, and issues a barrier so later packets use the normal receive path.

Etthtool wrappers combine original conduit stats/registers with DSA CPU and cascade port stats, prefixing switch-port strings so outputs remain distinguishable. The `tagging` store path looks up a new tag driver by name and calls `dsa_tree_change_tag_proto()` with module reference handoff rules. LAG setup creates conduit state if needed, then joins the CPU port to the LAG; teardown leaves the LAG and only tears down the conduit if no DSA user uppers remain.

## Dependencies
The file depends on ethtool, netdevice, sysfs, device links, PHY stats, DSA tag registry helpers, tree tag-change logic, and per-port LAG helpers.

## Integration Points
`dsa.c` calls conduit setup/teardown while bringing a tree up or down. `tag.c` uses `dev->dsa_ptr` during receive. The sysfs tagger attribute integrates user-initiated protocol changes with DSA tree rebinding. Netdevice LAG paths call the LAG helpers for CPU-port aggregation.

## Risks
The `dev->dsa_ptr` publication and clearing depend on memory barriers because taggers without ethertype headers alter receive dispatch. Tag protocol changes are rejected if user or conduit devices are up. Etthtool replacement must preserve and restore original operations correctly. LAG teardown must not remove shared conduit state while other DSA user ports still depend on it.

## Test and Build Signals
Build signals come from `CONFIG_NET_DSA`. Runtime signals include conduit MTU including tag overhead, `/sys/class/net/<conduit>/dsa/tagging` showing the active tagger, ethtool stats including prefixed DSA port counters, successful tagger changes while interfaces are down, and clean LAG CPU-port join/leave behavior.
