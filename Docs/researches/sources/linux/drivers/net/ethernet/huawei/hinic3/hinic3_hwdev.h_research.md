# Research: sources/linux/drivers/net/ethernet/huawei/hinic3/hinic3_hwdev.h

## Purpose
Declares the central PCI adapter, hardware device, auxiliary device, and event structures used by the HINIC3 lower-layer and NIC service drivers.

## Important APIs/Data Structures
`struct hinic3_pcidev` owns PCI BAR mappings, DB/DWQE information, auxiliary devices, and attach/detach state. `struct hinic3_hwdev` owns all core subsystems: HWIF, config management, AEQs/CEQs, mailbox, CMDQs, workqueues, PF-to-management channel, features, WQ page size, function state, and chip-present flag. `struct hinic3_event_info` carries service/type plus event payload. `struct hinic3_adev` wraps `auxiliary_device` and an optional event callback.

## Control Flow
The header declares core lifecycle (`hinic3_init_hwdev()`, `hinic3_free_hwdev()`) and API-stop notification (`hinic3_set_api_stop()`). Event delivery is indirect: lower layers keep `hinic3_adev` objects and call registered service callbacks with `hinic3_event_info`.

## Dependencies
Includes Linux auxiliary bus and PCI headers plus management interface definitions. It forward-declares command queue and HWIF types to avoid pulling implementation headers into all users.

## Integration Points
Used by PCI probe/remove in `hinic3_lld.c`, NIC auxiliary probe/event handling in `hinic3_main.c`, mailbox/management/EQ subsystems, and capability/config helpers.

## Risks
`struct hinic3_hwdev` is a shared mutable root object. Lifetime must be tied to PCI and auxiliary device detach ordering so service drivers do not dereference freed core state. Event type construction through `HINIC3_SRV_EVENT_TYPE()` assumes 16-bit service/type packing.

## Test/Build Signals
Build coverage validates struct visibility and event callback prototypes. Runtime validation includes auxiliary device attach/detach, event delivery, and PCI shutdown with chip-present transitions.
