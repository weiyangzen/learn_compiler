# Research: sources/linux/net/bridge/br_private_cfm.h

## Purpose

`br_private_cfm.h` defines the private data model and function prototypes for bridge Connectivity Fault Management support. It describes how bridge CFM Maintenance End Points, Continuity Check configuration, peer MEP state, CCM transmit parameters, and status are represented inside the bridge.

## Important APIs/Data Structures

Configuration types include `struct br_cfm_mep_create`, `struct br_cfm_mep_config`, `struct br_cfm_maid`, `struct br_cfm_cc_config`, and `struct br_cfm_cc_ccm_tx_info`. Status types include `struct br_cfm_mep_status` and `struct br_cfm_cc_peer_status`. Runtime state is stored in `struct br_cfm_mep` and `struct br_cfm_peer_mep`.

Declared APIs include MEP create/delete, MEP config set, CC config set, peer add/remove, RDI set, and CCM transmit control: `br_cfm_mep_create()`, `br_cfm_mep_delete()`, `br_cfm_mep_config_set()`, `br_cfm_cc_config_set()`, `br_cfm_cc_peer_mep_add()`, `br_cfm_cc_peer_mep_remove()`, `br_cfm_cc_rdi_set()`, and `br_cfm_cc_ccm_tx()`.

## Control Flow

The header itself does not implement control flow, but it defines the state that CFM code mutates. A MEP is created for a bridge instance with a domain, direction, and residence port ifindex. It is then configured with MD level, MEP ID, and unicast MAC. Continuity Check behavior is configured with an expected MAID and CCM interval, plus an enable bit. Peer MEP entries are attached to each MEP and carry delayed work for receive timeout detection. CCM transmission is controlled through periodic transmit information and delayed work, with sequence numbers and RDI state kept in the MEP.

## Dependencies

This header includes `br_private.h` and UAPI CFM definitions from `<uapi/linux/cfm_bridge.h>`. It depends on bridge types such as `struct net_bridge`, `struct net_bridge_port`, `struct mac_addr`, RCU heads, hlist nodes, and delayed work. Actual netlink parsing and dump integration is declared in `br_private.h` and implemented outside this file.

## Integration Points

`br_netlink.c` integrates CFM through `IFLA_BRIDGE_CFM` attributes and uses `br_cfm_mep_count()`, `br_cfm_peer_mep_count()`, `br_cfm_config_fill_info()`, and `br_cfm_status_fill_info()` declared in `br_private.h`. `struct net_bridge` contains `mep_list` when CFM is enabled. Port deletion paths use CFM port cleanup hooks so MEPs do not retain stale bridge-port references.

## Risks

CFM state combines RCU-managed object lifetime with delayed work and netlink-driven reconfiguration. Incorrect teardown can leave delayed work referencing freed MEP or peer objects. Sequence-number and timeout state must remain consistent with CCM enable/disable and transmit periods. Because `ifindex` is used at creation while runtime stores an RCU bridge-port pointer, port removal and rename scenarios need careful cleanup.

## Test/Build Signals

Build coverage requires `CONFIG_BRIDGE_CFM`. Runtime tests should exercise MEP create/delete, config changes, peer MEP add/remove, CCM enable/disable, transmit period refresh and stop, RDI updates, status dumps, and port deletion while CFM objects exist. Negative tests should cover duplicate instances, nonexistent ports, invalid intervals or MAIDs, and netlink status reads while delayed work is active.

