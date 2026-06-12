# Research: sources/linux/drivers/net/wireless/marvell/libertas/mesh.c

## Purpose
`mesh.c` implements Libertas mesh support for firmware that exposes mesh configuration and access commands. It detects mesh capability, starts/stops firmware mesh mode, creates a virtual `msh%d` netdev, exposes mesh sysfs controls, routes mesh RX/TX descriptors, and reports mesh ethtool statistics.

## Important APIs/data structures
Important public functions are `lbs_init_mesh`, `lbs_start_mesh`, `lbs_deinit_mesh`, `lbs_remove_mesh`, `lbs_mesh_set_channel`, `lbs_mesh_set_dev`, `lbs_mesh_set_txpd`, and the mesh ethtool helpers. Firmware access uses `struct cmd_ds_mesh_access`, `struct cmd_ds_mesh_config`, `struct mrvl_mesh_defaults`, and `struct mrvl_meshie`/`mrvl_meshie_val`.

## Control flow
`lbs_init_mesh` checks firmware major revision and capability flags, tries old or new mesh TLV IDs, and then stops firmware mesh until an interface opens. `lbs_start_mesh` creates the mesh device and adds the primary-device `lbs_mesh` sysfs switch. Opening `msh%d` starts the base interface if needed, rejects monitor mode, enables carrier/queue, and sends mesh start for the selected channel. Closing it sends mesh stop, stops queues, updates multicast filtering, and may stop the shared interface.

## Dependencies
The file depends on netdevice, cfg80211 wireless_dev mesh fields, sysfs device attributes, ethtool stats, command helpers, firmware constants in `host.h`, and TLV/mesh IE structures from `types.h`.

## Integration points
`main.c` calls mesh init/start/deinit/remove during card lifecycle. `rx.c` calls `lbs_mesh_set_dev` to select the primary or mesh netdev based on RX descriptor bits. `tx.c` calls `lbs_mesh_set_txpd` to mark outgoing mesh frames.

## Risks
Firmware compatibility is split between old TLV `TLV_TYPE_OLD_MESH_ID` and new `TLV_TYPE_MESH_ID`; choosing the wrong path can silently fail. Sysfs stores modify persistent firmware defaults, including boot behavior and mesh IE fields, so input validation is critical. Mesh and primary devices share driver state and TX queues, which can expose races during open/close and simultaneous transmission.

## Test/build signals
Build requires `CONFIG_LIBERTAS_MESH`. Runtime signals include `msh%d` registration, sysfs group creation, successful mesh start/stop commands, correct RX routing to `msh%d`, correct TX descriptor marking, and ethtool stats returning eight counters.
