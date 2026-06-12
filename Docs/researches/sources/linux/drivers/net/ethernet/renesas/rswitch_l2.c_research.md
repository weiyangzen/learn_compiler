# Research: sources/linux/drivers/net/ethernet/renesas/rswitch_l2.c

## Purpose
`rswitch_l2.c` implements switchdev and netdevice notifier support for R-Switch L2 bridge offload. It tracks which R-Switch ports are members of a common bridge, maps bridge/STP state to hardware learning and forwarding, updates hardware ageing time, and registers/unregisters the notifier blocks used by the R-Switch driver.

## Important APIs and Data Structures
- Public functions are `rswitch_update_l2_offload()`, `rswitch_register_notifiers()`, and `rswitch_unregister_notifiers()`.
- Notifier blocks are `rswitch_netdevice_nb`, `rswitch_switchdev_nb`, and `rswitch_switchdev_blocking_nb`.
- `rdev_for_l2_offload()` selects eligible ports by matching `priv->offload_brdev`, `rdev->brdev`, and the opened-port bitmap.
- `rswitch_change_l2_hw_offloading()` toggles learning bits (`FWPC0_MACSSA`, `FWPC0_MACHLA`, `FWPC0_MACHMA`) or forwarding bit (`FWPC0_MACDSA`) in `FWPC0(port)`.
- `rswitch_update_l2_hw_forwarding()` computes the forwarding mask and writes `FWPC2(port)` with allowed destination agents.
- Switchdev attributes handled are `SWITCHDEV_ATTR_ID_PORT_STP_STATE` and `SWITCHDEV_ATTR_ID_BRIDGE_AGEING_TIME`.

## Control Flow
Netdevice `NETDEV_CHANGEUPPER` events update a port's `brdev` when it links to or unlinks from a bridge master, then recompute the one bridge eligible for hardware offload. The implementation chooses a bridge only when at least two R-Switch ports share it. `rswitch_update_l2_offload()` first updates learning state for all ports, then forwarding state. Learning is requested in STP learning or forwarding state; forwarding is requested only in STP forwarding state.

For forwarding, the code starts with all agents masked and clears bits for ports that should participate in hardware forwarding. For each port newly offloaded or already offloaded, it writes `FWPC2` so the port can forward to the participating set while excluding self-forwarding. Then it starts or stops the hardware forwarding bit as needed. Switchdev blocking and nonblocking notifier paths delegate attribute handling through `switchdev_handle_port_attr_set()`. Object add/delete operations are not supported and return `-EOPNOTSUPP`.

## Dependencies
The file depends on bridge, netdevice notifier, switchdev, bitfield, MMIO, and R-Switch register APIs. It includes `rswitch.h` for private state, iteration macros, register bits, and `rswitch_modify()`, and `rswitch_l2.h` for its exported declarations. It also depends on core R-Switch code to implement `is_rdev()`, initialize `port_list`, track `opened_ports`, and call notifier registration/unregistration.

## Integration Points
The R-Switch core should register these notifiers during module/driver initialization and unregister them during teardown. Linux bridge and switchdev events drive offload changes. Hardware integration occurs through writes to forwarding registers `FWPC0`, `FWPC2`, and `FWMACAGC`. The per-port fields in `struct rswitch_device` are the integration surface between bridge events and the rest of the driver.

## Risks
The bridge-selection policy supports only one offloaded bridge and only when two local ports share it; additional bridges or mixed-port bridges fall back or partially offload. Notifier callbacks can occur while ports open or close, so `opened_ports` and `brdev` state must be current before hardware bits are changed. Unsupported switchdev objects return errors, which may affect bridge features expecting FDB or MDB offload. Ageing time is accepted only if it fits the hardware field. Hardware learning/forwarding state must be stopped when a bridge is removed or a port leaves forwarding state to avoid unintended L2 traffic leakage.

## Test and Build Signals
Build signals include successful linkage into `rswitch.o` with `rswitch_main.o` providing `is_rdev()` and `rswitch_modify()`. Runtime signals include successful notifier registration, bridge enslave/release events updating `brdev`, STP state transitions toggling learning and forwarding, ageing-time updates writing hardware, expected `-EOPNOTSUPP` for unsupported switchdev objects, and clean notifier unregistration on module teardown.
