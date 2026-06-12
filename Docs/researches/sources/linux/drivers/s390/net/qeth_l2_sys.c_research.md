# Research: sources/linux/drivers/s390/net/qeth_l2_sys.c

## Purpose
This file defines qeth L2-specific sysfs attributes for bridgeport configuration and VNIC characteristics. It turns user-visible strings and booleans into calls to the L2 bridgeport and VNIC helper APIs implemented by the L2 discipline.

## Important APIs/Data Structures
- `qeth_l2_attr_groups[]` exports the L2 sysfs groups.
- Bridgeport attributes include `bridge_role`, `bridge_state`, `bridge_hostnotify`, and `bridge_reflect_promisc`.
- VNIC characteristic attributes under the `vnicc` group include `flooding`, `mcast_flooding`, `learning`, `learning_timeout`, `takeover_setvmac`, `takeover_learning`, `bridge_invisible`, and `rx_bcast`.
- `qeth_l2_vnicc_sysfs_attr_to_char()` maps attribute names to qeth VNIC characteristic bitmasks.

## Control Flow
Bridgeport read paths first verify `qeth_bridgeport_allowed()`, then query cached or hardware state under `card->sbp_lock`. Bridgeport write paths parse string or boolean values, take `card->conf_mutex` and `card->sbp_lock`, enforce mutual exclusion with VNIC or reflect-promisc state, and either call hardware helpers when reachable or update cached options while offline. VNIC show/store handlers map the sysfs attribute name to a VNIC bit, then call `qeth_l2_vnicc_get_state()`, `qeth_l2_vnicc_set_state()`, `qeth_l2_vnicc_get_timeout()`, or `qeth_l2_vnicc_set_timeout()`.

## Dependencies
The file depends on `qeth_core.h` for card state and locking members, and `qeth_l2.h` for bridgeport and VNIC helper declarations. It uses Linux sysfs/device APIs and string/boolean parsing helpers.

## Integration Points
The exported attribute groups are attached by L2 device setup in `qeth_l2_main.c`. Bridgeport attributes feed into SETBRIDGEPORT operations and bridge host notification mode. VNIC attributes feed into IPA VNICC commands and enforce the mutual exclusion between bridgeport mode and VNIC characteristics.

## Risks
The same user-visible state can be cached offline or applied online, so error rollback must keep cached options accurate. Bridgeport direct role changes are forbidden while reflect-promisc is active; missing that guard would create conflicting control modes. Attribute-name-to-characteristic mapping returns zero for unknown names, so adding new sysfs files requires updating the mapper. The show paths expose `n/a` strings for unsupported or busy states, which user scripts may depend on.

## Test/Build Signals
Build validation comes from successful compilation with the L2 helper prototypes. Runtime checks include presence of the bridgeport files and `vnicc` directory, correct `n/a` output when features are unsupported or mutually excluded, role parsing for `primary`, `secondary`, and `none`, boolean host notification toggles, reflect-promisc mode transitions, and VNIC state/timeout round trips.
