# Research: sources/linux/net/dsa/dsa.c

## Purpose
This file is the DSA topology and lifecycle core. It parses switch descriptions, constructs switch trees and ports, assigns CPU ports and tag protocols, registers switches and user interfaces, sets up conduits and LAG ID spaces, handles shutdown/suspend/resume, and initializes the DSA module.

## Important APIs and Data Structures
Global state includes `dsa_tree_list`, protected by `dsa2_mutex`, an ordered workqueue `dsa_owq`, and the forwarding-offload bridge bitmap. Key exported APIs include `dsa_register_switch()`, `dsa_unregister_switch()`, `dsa_switch_shutdown()`, PM helpers, `dsa_switch_find()`, `dsa_port_from_netdev()`, `dsa_db_equal()`, FDB/MDB duplicate checks, HSR helper operations, LAG mapping helpers, bridge numbering helpers, and `dsa_tree_change_tag_proto()`.

The central objects are `struct dsa_switch_tree`, `struct dsa_switch`, `struct dsa_port`, routing `struct dsa_link`, `struct dsa_lag`, and `struct dsa_bridge`.

## Control Flow
Probe begins in `dsa_register_switch()`, which locks `dsa2_mutex`, parses OF or platform data, touches all ports, attaches the switch to a tree, and attempts `dsa_tree_setup()`. Tree setup first builds DSA routing links from `link` phandles, assigns CPU ports with local preference and first-CPU fallback, sets up switches, shared and non-shared ports, conduits, and LAG ID arrays. Partial failures unwind in reverse order.

Switch setup allocates devlink, registers the switch notifier, calls driver setup, synchronizes the selected tag protocol with driver state, creates a user MDIO bus when needed, and registers devlink. Port setup registers devlink ports, enables CPU/DSA ports and phylink for shared ports, creates user netdevs for user ports, or disables unused ports.

Tag protocol changes are exposed through `dsa_tree_change_tag_proto()`. They require RTNL, reject changes while user or conduit devices are up, notify switches to change protocol, and then bind new tagger connection/disconnection state.

Module init creates the ordered workqueue, registers user notifiers, installs the DSA packet handler, registers rtnetlink ops, and publishes DSA stubs. Cleanup reverses those steps.

## Dependencies
This file depends on netdevice, rtnetlink, OF parsing, devlink wrappers, conduit handling, port helpers, switch notifiers, tag registry, user netdev code, scheduler workqueues, and DSA stubs.

## Integration Points
Switch drivers call `dsa_register_switch()` and `dsa_unregister_switch()`. Tag drivers are acquired through `tag.c`. User netdev handling and switchdev events are delegated to `user.c` and `port.c`. The packet receive path is installed through `dsa_pack_type` from `tag.c`. Built-in network code accesses selected functionality through `dsa_stubs`.

## Risks
Tree setup is all-or-nothing only after topology completeness; incomplete routing returns success-like zero to wait for more switches. CPU-port/tagger selection must be consistent across a tree. Error unwind order is critical because ports may schedule work that references shared ports. Shutdown manually unlinks uppers to avoid conduit unregister deadlocks. Global tree state requires `dsa2_mutex`; tag changes additionally rely on RTNL.

## Test and Build Signals
Build requires `CONFIG_NET_DSA`. Runtime signals include "DSA: tree N setup" and "torn down" messages, successful switch probe/remove, visible user netdevs, devlink ports, DSA packet handler registration, rtnetlink `dsa` kind registration, and clean suspend/resume/shutdown behavior.
