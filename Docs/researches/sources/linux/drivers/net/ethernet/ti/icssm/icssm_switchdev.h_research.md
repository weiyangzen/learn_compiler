# Research: sources/linux/drivers/net/ethernet/ti/icssm/icssm_switchdev.h

## Purpose
`icssm_switchdev.h` is the small public/private switchdev interface for ICSSM. It exposes notifier registration and netdevice identification helpers needed by the core and switch implementation.

## Important APIs/Data Structures
- Declares `icssm_prueth_sw_port_dev_check(const struct net_device *ndev)`, which identifies ICSSM switch-offload-capable netdevices.
- Declares `icssm_prueth_sw_register_notifiers(struct prueth *prueth)`.
- Declares `icssm_prueth_sw_unregister_notifiers(struct prueth *prueth)`.

## Control Flow
No code runs in this header. During probe, `icssm_prueth.c` calls the registration function after netdevices are registered. During remove, it calls the unregister function. Switchdev event dispatch uses the device-check helper to filter unrelated netdevices.

## Dependencies
Includes are inherited from including files; it depends on visible definitions of `struct net_device` and `struct prueth`. Implementations live in `icssm_prueth.c` for the device check and `icssm_switchdev.c` for notifier registration.

## Integration Points
This header links the core probe/remove lifecycle to switchdev notifier management. It also links switchdev filtering to the netdevice feature bit set during `icssm_prueth_netdev_init`.

## Risks
The helper contract is intentionally narrow: if the netdev feature used for offload changes, event filtering must stay aligned. Missing prototypes here would compile-break the cross-file notifier wiring. Since `struct prueth` is not declared in this header, include order must provide it before prototypes are used.

## Test/Build Signals
Build validation is direct: the three declared functions must match their definitions and callers. Runtime signals are successful switchdev notifier registration on probe and clean unregister on remove, with switchdev events ignored for non-ICSSM netdevices.
