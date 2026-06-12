# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpaa2-eth-devlink.c

## Purpose
This file implements DPAA2 Ethernet devlink support: device version reporting, devlink allocation/registration, port registration, parser-error trap registration, trap lookup from frame annotation parse results, and group-level trap action configuration.

## Important APIs/Data Structures
- `dpaa2_eth_trap_groups_arr` defines the parser error drops trap group.
- `dpaa2_eth_traps_arr` defines generic parser drop traps such as VXLAN, VLAN, ARP, IP, TCP, UDP, SCTP, GTP, and ESP parsing errors.
- `dpaa2_eth_dl_info_get()` reports the running DPNI version.
- `dpaa2_eth_dl_get_trap()` maps DPAA2 FAF error bits in `struct dpaa2_fapr` to registered devlink trap items.
- `dpaa2_eth_devlink_ops` provides info, trap init, individual trap action rejection, and group action configuration.
- Allocation/register helpers manage `priv->devlink`, `priv->devlink_port`, and `priv->trap_data`.

## Control Flow
The main driver allocates devlink, registers trap groups/traps, adds the devlink port, and later registers devlink globally. Trap initialization stores devlink trap contexts into a per-trap item array. RX error handling can call `dpaa2_eth_dl_get_trap()` to identify a parser trap from FAF bits and report it. Users cannot change individual trap actions; changing the parser-error group action updates DPNI error behavior to discard frames or send them to the error queue with frame annotations. Teardown unregisters traps/groups, port, devlink, and frees allocated trap data.

## Dependencies
The file depends on `dpaa2-eth.h`, kernel devlink APIs, DPNI management complex error configuration, DPAA2 frame annotation structures, and `DPAA2_FAS_RX_ERR_MASK`.

## Integration Points
The main DPAA2 Ethernet driver calls the exported `dpaa2_eth_dl_*` helpers during probe/remove and reports traps from RX error flow. Devlink users see a physical port, DPNI version info, and parser-error drop/trap controls.

## Risks
- Trap lookup depends on exact FAF bit positions; mismatches report the wrong parser error or none.
- Individual trap actions intentionally return `-EOPNOTSUPP`; tools must use group action instead.
- The error label `trap_groups_unregiser` is misspelled but only as a label; functionally harmless.
- Trap data allocation and registration must be unwound in exact reverse order to avoid leaks.

## Test/Build Signals
Build requires `NET_DEVLINK` selected by DPAA2 Ethernet. Runtime signals include `devlink dev info` showing `dpni` version, a registered physical devlink port, listed parser-error traps, working group action set to drop/trap, and trap reports for parser-marked RX errors.
