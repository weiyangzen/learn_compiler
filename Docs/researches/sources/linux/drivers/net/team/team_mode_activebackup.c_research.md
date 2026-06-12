# Research: sources/linux/drivers/net/team/team_mode_activebackup.c

## Purpose
`team_mode_activebackup.c` implements the team active-backup mode. It keeps exactly one selected active port for transmit and accepts receive traffic as active only from that port, leaving other ports available as backups under userspace control.

## Important APIs/data structures
The private mode state is `struct ab_priv`, containing an RCU-protected `active_port` pointer and an option-instance pointer used to signal changes. The mode option table `ab_options[]` exposes `activeport` as a `TEAM_OPTION_TYPE_U32` containing the selected port ifindex.

The mode callbacks are `ab_receive()`, `ab_transmit()`, `ab_port_leave()`, `ab_init()`, and `ab_exit()`, wired through `ab_mode_ops` and `ab_mode`. Module init and exit call `team_mode_register()` and `team_mode_unregister()`.

## Control flow
When the mode initializes, it registers the `activeport` option with the core. Setting the option walks the team's port list under RTNL and stores the matching port with `rcu_assign_pointer()`. Getting the option returns the active port ifindex or zero.

Transmit dereferences the active port under bottom-half RCU and sends the skb through `team_dev_queue_xmit()`. If no active port exists, the skb is dropped. Receive compares the ingress port with the RCU active port and returns `RX_HANDLER_ANOTHER` only for the active port; backup ports return `RX_HANDLER_EXACT`.

If the active port leaves, the mode clears `active_port` and marks the option instance changed so userspace can observe the update.

## Dependencies
This mode depends on the team core mode API, team option API, RCU pointer helpers, RTNL-protected port lists, skb freeing, and netdevice LAG transmit type definitions.

## Integration points
The module advertises `MODULE_ALIAS_TEAM_MODE("activebackup")`, letting userspace mode selection autoload it. It integrates with the team core through the `team_mode` registration, `team_options_register()`, `team_option_inst_set_change()`, and `team_dev_queue_xmit()`.

## Risks
The active port is an RCU pointer into the core-owned port list. Port removal must clear it before the port can be freed, and transmit/receive paths must use the correct RCU dereference flavor. Userspace must select a valid active port; otherwise transmit drops all packets.

Unlike some modes, active-backup does not rewrite port MAC addresses. The Kconfig help notes that userspace is responsible for MAC setup, so misconfiguration can cause traffic loss after failover.

## Test/build signals
Build signals include successful compilation as `team_mode_activebackup` and resolution of team core exported APIs. Runtime tests should create a team in active-backup mode, set and get `activeport`, transmit only on the selected port, verify receive behavior on active versus backup ports, remove the active port, observe the option change to zero, and switch active ports while traffic is running.
