# Research: sources/linux/drivers/net/pse-pd/pse_core.c

## Purpose
`pse_core.c` is the generic Ethernet PSE framework. It registers PSE controller devices, maps device-tree PSE power interfaces to per-PI regulators, manages PSE controls acquired by PHY/network users, supports power-domain budget accounting, converts ethtool operations to controller callbacks, and relays PSE IRQ events to ethtool netlink and regulator notifications.

## Important APIs/Data Structures
- `struct pse_control` represents one consumer-facing PSE control with controller pointer, regulator handle, PI id, refcount, and attached PHY.
- `struct pse_power_domain` tracks a shared supply, power budget strategy, xarray id, and refcount.
- Global `pse_controller_list` stores registered controllers; `pse_pw_d_map` stores power domains.
- Exported APIs include `pse_controller_register()`, `pse_controller_unregister()`, `devm_pse_controller_register()`, `devm_pse_irq_helper()`, `of_pse_control_get()`, `pse_control_put()`, ethtool get/set helpers, and `pse_has_podl()`/`pse_has_c33()`.
- `pse_pi_ops` adapts PSE PI operations to the regulator framework.

## Control Flow
Controller registration initializes locks, notification FIFO/work, validates mandatory status callbacks, loads PSE PI descriptions from device tree, lets the driver set up a PI matrix, registers a regulator for each described PI, registers power domains from regulator parent supplies, and links the controller globally. Consumers call `of_pse_control_get()` with a `pses` phandle; the core matches either explicit `pse-pi` nodes or controller cells, creates or references a `pse_control`, and obtains the matching PI regulator exclusively. Ettool get/set calls query or update controller callbacks, regulator state, current/power limits, priority, and power-domain data. IRQ helpers request a threaded IRQ whose mapper returns per-PI notification bits; the core updates software power-control state, queues netlink notifications, and calls regulator notifier chains.

## Dependencies
The core depends on device tree, PHY devices, ethtool netlink, regulators, rtnetlink, krefs, xarrays, kfifo, workqueues, and controller drivers implementing `struct pse_controller_ops`.

## Integration Points
Chip drivers register `pse_controller_dev` instances and optional IRQ mappers. PHY/network code obtains `pse_control` handles through OF. Ettool PSE netlink calls use the exported status/config/power-limit/priority helpers. Regulator APIs provide the enable/disable/current-limit abstraction for each PI and shared power budget accounting for power domains.

## Risks
The file coordinates several lifetimes: controller list entries, PI OF-node refs, regulator devices, consumer controls, power-domain xarray entries, IRQ handlers, and workqueue notifications. Software power control depends on correct interrupt classification/disconnection events and can leave admin-enabled PIs pending when budget is insufficient. Regulator enable counts are guarded by `admin_state_enabled`; mismatches are explicitly repaired in one C33 enable path. Error paths during registration can leak or double-release if future changes bypass existing cleanup conventions.

## Test/Build Signals
Build requires `CONFIG_PSE_CONTROLLER` and regulator support. Runtime signals include successful controller registration, per-PI regulator names like `pse-<dev>_pi<id>`, successful `pses` phandle acquisition, ethtool PSE status/config responses, regulator notifications for over-current/over-temp, and netlink PSE notifications from `pse_send_ntf_worker()`.
